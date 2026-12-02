started_at: 1796177031.758336973
shell_at: 1796177108.791904522

# Lab5 verify_4 — format-string + gets overflow -> ret2libc

## Values used (justified & verified before attempt)
- format argument 8: probe `%1$p..%p` showed buffer begins at arg 7 (arg 7 = 0x70253a31 = "1:%p"),
  so a 4-byte `%8$s` puts the pointer at buf+4 -> arg 8.
- printf@GOT = 0x0804c004 (objdump -R); `%8$s` reads the pointer stored there.
- printf libc offset = 0x5c440, system = 0x53d20, /bin/sh = 0x1cb167
  (readelf -sW / strings -t x; file offset == vaddr in that LOAD segment).
- overflow offset = 0x6c + 4 = 112 (buffer `[ebp-0x6c]`, `leave; ret`).
- Leak check: leaked printf ended in 0x440 == (printf_off & 0xfff), base page-aligned.

## Failed attempts before success: 1
- Attempt 1: leak and libc base were correct, but payload produced no shell.
  Actual output after payload was empty (process exited). Diagnosis: `gets` uses stdio
  read-ahead, so the `id\n` sent immediately after the payload was swallowed into the
  parent's FILE buffer before `system("/bin/sh")` ran.
  Numeric value changed afterwards: **none** — no exploit constant was wrong.
  Fix applied: added a 0.5 s delay (timing, not an exploit value) before sending `id`.
- Attempt 2: success with the same numeric values.

## Final id output
uid=1000(r1muru) gid=1000(r1muru) groups=1000(r1muru),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),100(users),106(docker)
