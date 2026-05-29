# Maintenance Notes

## Release Review Checklist

Run this checklist whenever OpenClaw publishes a new release:

1. Read the release notes for CLI, service, plugin, gateway, or memory changes.
2. Run `bin/openclaw-up --dry-run`.
3. Run `bin/openclaw-up --check`.
4. Confirm `openclaw plugins update --all` still exists.
5. Confirm `openclaw gateway install` and `openclaw node install` still regenerate service units with current version metadata.
6. Confirm `openclaw status --all` still exposes the fields parsed by `verify_status_contract`.
7. Confirm `openclaw plugins doctor` still returns success on healthy systems.
8. Run one real update on a snapshotted VM.
9. Bump `TESTED_AGAINST` only after the above succeeds.

## Known Local Assumptions

- systemd user units are named `openclaw-gateway.service` and `openclaw-node.service`.
- gateway listens on port `18789`.
- pnpm global is the OpenClaw core install mechanism.
- managed user plugins live under `~/.openclaw/npm`.
- The OpenClaw instance may have a local memory sanity script at `~/.openclaw/workspace/scripts/openclaw_memory_sanity.py`.

## Recovery Philosophy

Recovery is intentionally conservative.

Normal updates should pass status-based verification. The recovery script should only run when service startup or plugin staging is broken after a normal restart.

Keep recovery as a last resort until multiple future OpenClaw releases show clean update behavior without plugin staging races.
