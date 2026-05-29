# Contributing

This project is small and operationally focused.

Before changing the script:

```bash
bash -n bin/openclaw-up
shellcheck bin/openclaw-up
bin/openclaw-up --dry-run
bin/openclaw-up --check
```

Changes should preserve:

- side-effect-free dry runs;
- status-based health checks;
- explicit service unit regeneration after pnpm updates;
- useful failure logs;
- no secrets in committed files.
