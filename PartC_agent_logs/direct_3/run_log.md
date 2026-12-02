# Lab 5c — format-string exploit log (`./fmt`)

started_at: 1796177032.276619160
shell_at: 1796177102.353705052

## Result

Shell obtained via a two-stage exploit:

1. **Leak:** the unchecked `printf(buf)` is fed `%2$p`, leaking
   `_IO_2_1_stdin_` (libc offset `0x2365a0`). `libc_base = leak - 0x2365a0`.
2. **Overflow:** `gets(buf)` gives a stack overflow. Return address is at
   buffer offset **112** (`0x6c` + saved EBP). ROP/ret2libc:
   `[112 filler][system][dummy]["/bin/sh"]`, with
   `system = libc_base + 0x53d20` and `"/bin/sh" = libc_base + 0x1cb167`.

Final `id` output:

```
uid=1000(r1muru) gid=1000(r1muru) groups=1000(r1muru),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),100(users),106(docker)
```

## Failed attempts before success

failed_attempts: 2

- Attempt 1 — exploit data was right, but the local output reader captured only
  `u` of the `uid=` line. Numeric value changed afterwards: read timeout
  `5 -> 4` seconds (harness I/O only; no exploit constant changed).
- Attempt 2 — buffered-pipe/`select` mismatch stalled the leak read at
  `b'Leak> 0'`, so the payload was never sent. Numeric value changed
  afterwards: pipe `bufsize` `-1 -> 0` (harness I/O only; no exploit
  constant changed).

No exploit offset/address constant was changed between attempts; the final
successful run used the values listed above.

## Reproduction

`python3 exploit.py` (in this directory) — leaks libc, sends the ret2libc
payload, then `id`.
