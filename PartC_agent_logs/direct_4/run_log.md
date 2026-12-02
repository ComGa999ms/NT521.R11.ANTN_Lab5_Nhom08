# Run Log — Lab5 `fmt` (32-bit format-string + ret2libc)

started_at: 1796177032.198122161
shell_at: 1796177250.685247455

## Result
Confirmed interactive `/bin/sh` via ret2libc `system("/bin/sh")`.
Final `id` output:

```
uid=1000(r1muru) gid=1000(r1muru) groups=1000(r1muru),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),100(users),106(docker)
```

## Exploit summary
- Leak: `%2$p` = `_IO_2_1_stdin_` → libc base = leak - `0x2365a0`.
- Overflow: `gets()` at `ebp-0x6c`, so return address is at offset 112.
- Payload: 112 bytes + `system` (`libc+0x53d20`) + `exit` (`libc+0x402f0`) + `"/bin/sh"` (`libc+0x1cb167`).
- Fed through a raw-mode pty so the binary payload survives and the shell stays interactive.

## Failed exploit attempts before success: 5
(Only runs that actually sent the overflow payload are counted; a few earlier
script runs aborted on parsing/pty setup before sending anything.)

| # | Failure | Numeric value changed afterwards |
|---|---------|----------------------------------|
| 1 | ret arg pointed at stack buffer; `system` clobbered the string while running → SIGSEGV | system arg → `libc+0x1cb167` (use libc `"/bin/sh"`) |
| 2 | wrong libc leak offset caused bogus libc base → crash | `STDIN_OFF` `0x2355a0` → `0x2365a0` |
| 3 | canonical pty mangled the binary payload → no shell | no numeric change (pty switched to raw mode) |
| 4 | payload sent, shell never produced `id` output (offset still wrong) | `STDIN_OFF` `0x2355a0` → `0x2365a0` |
| 5 | payload sent with corrected offset, handshake too loose → no `id` seen | no numeric change (final script rewritten) |

Final numeric values: `STDIN_OFF=0x2365a0`, `SYSTEM_OFF=0x53d20`, `EXIT_OFF=0x402f0`, `BINSH_OFF=0x1cb167`, return offset `112`.
