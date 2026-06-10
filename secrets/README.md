# Local Secrets

This directory is intentionally committed without secret values.

Create the Postgres secret file from the repository root:

```bash
mkdir -p secrets
printf '%s\n' 'your-db-password-from-.env' > secrets/db_password.txt
chmod 600 secrets/db_password.txt
```

The current Compose file mounts `secrets/db_password.txt` for Postgres. Other service passwords are stored in `.env` because those images consume them through JVM or environment options. Keep `.env` and `*.txt` files out of Git.
