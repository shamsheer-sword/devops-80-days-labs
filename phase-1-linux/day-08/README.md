# Day 08 - Linux Firewalls (`ufw`) & SSH Key-Based Hardening

## Concepts Practiced
- Generated an Ed25519 SSH key pair with `ssh-keygen -t ed25519`
- Configured baseline `ufw` rules (deny incoming, allow outgoing, explicitly allow `22/tcp`, `80/tcp`, `443/tcp`)
- Structured an SSH host alias configuration (`sample_ssh_config`)
- Verified private key permission enforcement (`chmod 600` required; `777` rejected)

## Troubleshooting Takeaway
- **SSH `Permission denied (publickey)` / `UNPROTECTED PRIVATE KEY FILE`:** Always check permissions first (`~/.ssh` = `700`, `authorized_keys` = `600`, private key = `600`), and never commit private keys to Git.
