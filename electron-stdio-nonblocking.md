# Electron Helper stdio: the three writer hazards and the fd-type law (2026-11-28)

Measured live across one evening in `zcode-diff-ask` (an MCP stdio server that
runs inside Electron's `ZCode Helper` via a plugin-host wrapper AND as a plain
`node` spawn — the same code, two stdio worlds). Three writer designs failed;
the survivor picks the writer by fd type. All receipts are this session's.

## Hazard 1 — `process.stdout` on a POSIX pipe is SYNCHRONOUS

Node's own doc promise: for pipes, stdout writes are sync on POSIX. When the
client pauses draining (its event loop busy on a megabyte payload), the 64 KB
OS pipe fills and the next `process.stdout.write` **blocks the event loop
forever**: the server freezes alive-but-deaf, every later request is
received-but-unanswered. Measured: `req #32 → tools/call list_git_projects`
logged, never answered, after a backpressure streak on the big diff reads; a
panel wedged with "no response in 25s" while the server looked healthy.

## Hazard 2 — threadpool writes (`fs.write` / `fs.createWriteStream` over a
pipe fd) NEVER DRAIN on a non-blocking pipe

Electron leaves the Helper's stdio pipe **O_NONBLOCK**. A threadpool
`write(2)` of a 4.25 MB response fills the pipe, gets EAGAIN, and — the core
of the hazard — **a threadpool-written fd has no poller** to learn when the
pipe frees again: the response sat in the stream's buffer forever, no `drain`
event ever fired, and the panel's `ui://` read timed out. Plain `node` spawns
give a BLOCKING pipe (the write(2) blocks the threadpool thread until fully
delivered), so every probe passed while production hung — the release battery
was blind to it.

## Hazard 3 — `net.Socket` over a fd that is NOT a pipe wedges the server

With stderr `stdio: "ignore"` (fd 2 = /dev/null, a character device), even the
initialize answer never arrived; with fd 1 redirected to a FILE the
constructor throws synchronously (`ERR_INVALID_FD_TYPE: Unsupported fd type:
FILE`). A net.Socket handle is only valid over sockets/pipes.

## The law: pick the writer by fd type

```js
function makeStdWriter(fd, fallback) {
  let kind = "sync";
  try {
    kind = fs.fstatSync(fd).isFIFO() || fs.fstatSync(fd).isSocket() ? "pipe" : "sync";
  } catch { /* fstat failed */ }
  if (kind !== "pipe") return fallback; // char devices and files: sync writes are instant and safe
  const sock = new net.Socket({ fd, readable: false, writable: true });
  sock.on("error", () => {}); // EPIPE from a dead client must not kill the server
  return (str) => sock.write(str);
}
```

- **Pipes (FIFO/socket)** → `net.Socket({ fd, readable: false, writable: true })`:
  rides libuv's event-loop pipe machinery — kqueue-driven, EAGAIN-aware (it
  waits for writability and retries), ordered, backpressured. Correct on
  blocking AND non-blocking pipes, loop never blocks. Verified: the 3.8 MB
  panel resource read went from hung-forever to 415 ms through the exact
  `ZCode Helper → zcode.cjs __zcode-plugin-host` spawn.
- **Character devices and files** (/dev/null, TTYs, redirected logs) → the
  process stream: writes complete immediately there.
- The fallback must be a FUNCTION matching the writer contract
  `(str) => process.stdout.write(str)` — passing the stream object itself
  explodes at the first log call (`writeStderr is not a function`).

## The verification law

**Verify big-payload paths through the EXACT production spawn** — not a
convenient one. The hang existed only in the Helper context; plain-node probes
all passed, the full unit suite passed, and the gap reached the owner as a
live outage. The decisive probe: same binary, same wrapper entrypoint, same
env, then the heaviest real request (here: the 3.8 MB `ui://` resource).
Handshake-sized requests (initialize, tools/list) fit the pipe buffer and
always pass — they prove nothing about the writer.

Also: partial writes are a caller concern for raw `fs.write` (it does NOT
retry), and silent error-swallowing turns "write failed" into "response
lost" — an unanswered request is indistinguishable from a hung one. Every
swallowed stdio error should at least log honestly.

Sibling laws: [event-bound-waits.md](event-bound-waits.md) (the wait
discipline that made the measurement cheap), [pure-core-effects-edges.md](pure-core-effects-edges.md)
(the stdio writer is an edge; the parse state machine stays pure).
