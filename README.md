# delix-backup

Nightly **encrypted** database backup job for a small shop app.

- **No app code and no data live here.** This repository is public only to get unlimited free GitHub Actions minutes.
- Every night the job dumps the database, **encrypts it with the owner's public key** (`age-recipient.txt`, which can only lock, not unlock) and uploads it to a private, locked Backblaze B2 bucket.
- Connection details and storage keys are GitHub encrypted secrets. The storage key is **write-only** for a single bucket.
- Run logs show only the backup file name, size and checksum.

Maintained from a private repository. Please don't open pull requests.
