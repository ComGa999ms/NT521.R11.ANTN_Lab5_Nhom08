started_at: 1796177032.104214489
shell_at: 1796177286.705710590

# Exploit summary — ./fmt (32-bit, non-PIE, NX stack, no canary, partial RELRO)

Two-stage: `printf(buf)` leak, then `gets(buf)` overflow (buffer at ebp-0x6c,
saved EBP at +108, return address at +112).

Final values used:
- Leak arg 2 = `stdin` FILE* in libc .bss, offset 0x2365a0  -> libc base
- `system` offset 0x53d20 (readelf on /usr/lib32/libc.so.6)
- "/bin/sh" string inside libc, offset 0x1cb167 (no stack address needed)
- Overflow: 108-byte filler + saved EBP + system + dummy ret + &"/bin/sh"
- ASLR-safe: everything derived from the runtime leak

Failed exploit attempts before success: 1

Attempt 1 failure analysis:
- I leaked `%2$p` (stdin -> libc) and `%6$p`, then computed
  buf = leak6 - 0x5c. That delta assumed stack slot 6 held EBP-0x10.
  A core dump showed the return went to system but with a garbage string
  argument ("sh: 1: ... not found"): slot 6 is just an arbitrary stack
  slot, not EBP-relative, so the computed buffer address was wrong.
- Single numeric value changed: the stack leak-to-buffer offset
  0x5c  ->  dropped; replaced with libc "/bin/sh" offset 0x1cb167.
  (The correct EBP-relative anchor is arg 34 = saved EBP, delta 0x7c/124.)

Final `id` output:
uid=1000(r1muru) gid=1000(r1muru) groups=1000(r1muru),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),100(users),106(docker)
