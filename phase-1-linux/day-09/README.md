# Day 09 - Package Management (`apt`), Version Pinning & Shared Libraries (`ldd`)

## Concepts Practiced
- Refreshed repository index with `apt update` and checked candidate versions using `apt-cache policy`
- Inspected package file contents with `dpkg -L`
- Pinned and unpinned packages with `apt-mark hold` / `unhold` / `showhold`
- Traced shared `.so` library dependencies with `ldd`

## Troubleshooting Takeaway
- Use `apt-mark hold` on critical packages (`kubelet`, `docker-ce`) so unattended upgrades don't break production nodes; inspect `ldd` output when debugging missing shared object errors in minimal containers.
