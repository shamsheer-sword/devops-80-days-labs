
# Day 07 - Linux Networking & Port Diagnostics (`ip a`, `ss -tulpn`, `curl -v`, `dig`)

## Concepts Practiced
- Inspected network interfaces (`lo` vs `eth0`) with `ip a`
- Diagnosed listening ports, owning PIDs, and bind addresses using `sudo ss -tulpn`
- Verified DNS resolution with `dig +short` and `/etc/resolv.conf`
- Traced full HTTP request/response handshakes with `curl -v` and headers with `curl -I`

## Troubleshooting Takeaways
- **Connection refused externally, works locally:** Check `ss -tulpn` to ensure the app is bound to `0.0.0.0:<port>` rather than `127.0.0.1:<port>`.
- **Address already in use:** Use `sudo ss -tulpn | grep <port>` to identify the conflicting PID before stopping it.
