# Fluent Bit v3.2.2 Hang — Diagnostic Evidence

Related issue: https://github.com/fluent/fluent-bit/issues/9927

## Environment

- **Fluent Bit**: v3.2.2
- **OS**: Ubuntu 22.04.5 LTS
- **Kernel**: 5.15.0-170-generic
- **OpenSSL**: 3.0.2
- **Architecture**: x86_64

## Configuration

- `input:forward` on port 24224 with **TLS enabled** (receiving logs from remote nodes)
- `input:tail` reading local log files
- `output:stackdriver` forwarding to GCP Cloud Logging
- `storage.type filesystem`

## Symptoms

- Fluent Bit process appears healthy: `active (running)` for 6+ days
- HTTP metrics endpoint (port 2020) responds normally
- `output_proc_records_total` counter is **frozen** — does not increment across samples
- No new logs forwarded to the output destination
- Load average elevated due to CPU spin

## Evidence

### 1. Output counter frozen (two samples, 15s apart)

```
$ curl -s http://localhost:2020/api/v1/metrics/prometheus | grep output_proc_records
fluentbit_output_proc_records_total{name="stackdriver.0"} 9123353 1783470664694

# 15 seconds later:
fluentbit_output_proc_records_total{name="stackdriver.0"} 9123353 1783470677593
```

Counter stuck at 9,123,353. Zero errors, zero retries:
```
fluentbit_output_errors_total{name="stackdriver.0"} 0
fluentbit_output_retries_total{name="stackdriver.0"} 0
```

### 2. Storage API — chunks stuck busy

```
$ curl -s http://localhost:2020/api/v1/storage
{
  "storage_layer": {"chunks": {"total_chunks":4, "mem_chunks":4}},
  "input_chunks": {
    "tail.0": {
      "chunks": {"total":4, "up":4, "down":0, "busy":3, "busy_size":"15.5K"}
    },
    "forward.1": {
      "chunks": {"total":0, "up":0, "down":0, "busy":0}
    }
  }
}
```

3 out of 4 chunks permanently stuck in `busy` state.

### 3. Thread states

```
$ cat /proc/<pid>/task/*/comm /proc/<pid>/task/*/wchan
Thread 2034154: fluent-bit      wchan=0 (running)
Thread 2034155: flb-pipeline    wchan=0 (running)    ← SPINNING
Thread 2034156: flb-logger      wchan=ep_poll
Thread 2034157: flb-pipeline    wchan=hrtimer_nanosleep
Thread 2034158: flb-out-stackdr wchan=ep_poll        ← STARVED
Thread 2034159: monkey: server  wchan=ep_poll
Thread 2034160: monkey: clock   wchan=hrtimer_nanosleep
Thread 2034161: monkey: wrk/0   wchan=ep_poll
```

### 4. Strace on main engine thread (flb-pipeline, tid 2034155)

```
$ strace -p 2034155 -e trace=all -T (5 seconds)
[pid 2034155] read(89, 0x7f6e18c745ed, 2604) = -1 EAGAIN <0.000019>
[pid 2034155] read(89, 0x7f6e18c745ed, 2604) = -1 EAGAIN <0.000013>
[pid 2034155] read(89, 0x7f6e18c745ed, 2604) = -1 EAGAIN <0.000013>
[pid 2034155] read(89, 0x7f6e18c745ed, 2604) = -1 EAGAIN <0.000013>
... (continues for entire capture — ONLY read(89) EAGAIN calls)
```

All other threads blocked in `epoll_wait` or `clock_nanosleep`. **Zero write() syscalls from any thread.**

### 5. Syscall rate on spinning thread

```
$ strace -p 2034155 -c (2 seconds)
% time     seconds  usecs/call     calls    errors syscall
100.00    0.088144           5     17029     17029 read
```

**~8,500 failed read() calls/second**, 100% EAGAIN, zero useful work.

### 6. FD 89 identification

```
$ readlink /proc/<pid>/fd/89
socket:[243422702]

$ cat /proc/<pid>/fdinfo/89
flags: 02004002   (O_RDWR | O_NONBLOCK)

$ ss -tnei state established src :24224 dst <peer> dport = 36120
Recv-Q Send-Q  Local Address:Port    Peer Address:Port
0      0       10.0.0.1:24224        10.0.0.2:36120
     bytes_sent:2837 bytes_received:63877
     segs_out:17 segs_in:19
     lastsnd:314289964 lastrcv:314289920 lastack:314289896
```

**Key**: `lastrcv:314289920` = ~314,290 seconds = **~3.6 days** since last data received.
This is a TLS forward input connection that has been dead since the hang started.
The connection is TCP ESTABLISHED but completely idle — no data flowing.

### 6b. Raw TCP state from /proc/net/tcp

```
$ grep <inode> /proc/net/tcp
AE33A8C0:5EA0 C921A8C0:8D18 01 00000000:00000000 00:00000000 00000000 0 0 243422702
```

TCP state `01` = **ESTABLISHED**. `rx_queue:0`, `tx_queue:0`, no active timer.
The socket has zero bytes pending at the TCP level — the spin is driven entirely
by the TLS layer, not by kernel-level socket readability.

### 6c. Confirmed on second stuck node (different connection, same pattern)

```
$ strace -p <pipeline-tid> -c (2 seconds)
% time     seconds  usecs/call     calls    errors syscall
100.00    0.092971           5     17217     17217 read

Spinning on fd=518 → socket to 192.168.61.219:37148
lastrcv:4087151472 = ~47.3 days since last data received
```

Two independent nodes, two different dead TLS connections, identical spin behavior.

### 7. Journal logs (last entries before hang)

```
Jul 04 04:35:53 [error] [tls] error: unexpected EOF
Jul 04 04:35:53 [error] [input:forward:forward.1] could not accept new connection
... (repeated ~20 times between 04:35-09:10)
Jul 04 09:37:33 [error] [io_tls] handshake connection #113 timed out after 10 seconds
Jul 04 09:37:33 [error] [input:forward:forward.1] could not accept new connection
```

No journal entries after Jul 4 09:37:33 — the logger thread is also starved.

## Root Cause Analysis

### The spin loop

The bug is in `flb_tls_net_read_async()` (`src/tls/flb_tls.c`):

```c
retry_read:
    ret = tls->api->net_read(session, buf, len);  // SSL_read() → read(fd) → EAGAIN

    if (ret == FLB_TLS_WANT_READ) {
        io_tls_event_switch(session, MK_EVENT_READ);  // NO-OP (see below)
        flb_coro_yield(co, FLB_FALSE);                // yields, immediately resumed
        goto retry_read;                               // infinite loop
    }
```

### Why `io_tls_event_switch` is a no-op

```c
static inline int io_tls_event_switch(..., int mask) {
    if ((event->mask & mask) == 0) {  // event already registered for READ
        mk_event_add(...);            // SKIPPED
    }
    return 0;
}
```

When the connection's event is **already registered** for `MK_EVENT_READ` (which it is — the forward input plugin registered it at connection accept time), the switch function does nothing.

### Why the coroutine resumes immediately

After `flb_coro_yield()`, the engine's event loop calls `epoll_wait()`. The dead TCP
socket still has `EPOLLIN` set. Raw `/proc/net/tcp` confirms `rx_queue=0` and state
`ESTABLISHED` with no pending FIN — the socket has no actual data. The spin is driven
by level-triggered epoll semantics: the event was never consumed (because
`io_tls_event_switch` was a no-op), so epoll keeps reporting the fd as ready. The
engine sees the event and immediately resumes the coroutine.

### The cascade

1. A forward input TLS connection dies (peer disconnects ungracefully)
2. The socket stays ESTABLISHED but reports EPOLLIN continuously
3. `SSL_read()` → `read()` → EAGAIN (no actual data)
4. OpenSSL returns `SSL_ERROR_WANT_READ`
5. `flb_tls_net_read_async` yields, gets immediately resumed, retries → **tight spin**
6. The main engine thread (`flb-pipeline`) is monopolized by this spinning coroutine
7. **All other event processing is starved**: output flushes never run, timers don't fire, new connections can't be accepted
8. Output tasks never complete → chunks stay `busy` → no new chunks dispatched
9. The entire pipeline is dead, but the process appears healthy

### Why it's not detected

- The process is `active (running)` — systemd sees it as healthy
- The HTTP metrics endpoint (monkey threads) runs on separate threads — it responds fine
- `output_errors_total` and `output_retries_total` are 0 — the output plugin never gets a chance to error
- The only symptom is that `output_proc_records_total` stops incrementing

## Fix

Add a maximum retry counter to `flb_tls_net_read_async()` and `flb_tls_net_write_async()`.
After `FLB_TLS_WANT_READ_MAX_RETRIES` consecutive WANT_READ/WANT_WRITE iterations
with no progress, return -1 to close the stale connection. This breaks the spin loop
and allows the engine thread to resume normal event processing.
