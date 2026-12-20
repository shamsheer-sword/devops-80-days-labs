# Day 01 - Linux Filesystem, Permissions, Ownership & Sticky Bits

## Key Commands Practiced
- Inspected `/etc`, `/var/log`, and `/proc`
- Set `600` on secret `.env` files and `754` on executable scripts
- Configured `SGID` (`2000`) + `Sticky Bit` (`1000`) via `chmod 3770` on a shared team directory

## Troubleshooting Takeaway
- A directory requires the execute (`x`) bit to traverse (`cd`) and read file metadata (`ls -l`), even if `r` and `w` are granted.
