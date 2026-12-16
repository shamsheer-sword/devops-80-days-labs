# Day 03 - Log Triage & Text Processing (`grep`, `awk`, `sed`, `sort`, `uniq`)

## Concepts Practiced
- Filtering log streams and excluding noisy health checks with `grep -E` and `grep -v`
- Extracting columns (`$1` IP, `$7` endpoint, `$9` HTTP status) with `awk`
- Aggregating and ranking top error sources using `sort | uniq -c | sort -nr`
- In-place configuration updates and secret redaction using `sed -i`

## Solo Challenge Solutions
1. **HTTP 200 count (excluding `/health`):**
   ```bash
   grep -v "/health" access.log | grep -c " 200 "
[200~Unique IPs receiving HTTP 502:

Bash
grep " 502 " access.log | awk '{print $1}' | sort -u
Redact API_TOKEN in config.env:

Bash
sed -i 's/^API_TOKEN=.*/API_TOKEN=REDACTED/' config.env
Troubleshooting Takeaway
uniq only collapses adjacent duplicate lines; piping to uniq -c without sort first produces fragmented, inaccurate counts during incident triage.
