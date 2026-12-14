# NAS and OTA operations

- NAS access is **read-only by default**. Write only when explicitly confirmed by the user.
- **Know which file the builder reads.** Device YAMLs are read-only mounts from
  Infra's `esphome-config` GitOps checkout; edits in `.../home-automation/esphome/config/`
  never reach a build. For a canary on a branch, create a NEW native YAML in the
  builder `/config`. Acceptance = `esphome_version` hash changed (retained MQTT),
  never `status`, a visual check or a regular wake cadence alone.
- **Validate one device before batch OTA.** Confirm the running version and
  config hash, inspect device runtime logs for rollback, and verify one online
  measurement window followed by deep sleep. Use acceptance evidence for the
  exact candidate; normal hourly cycles are not a release gate. Device Builder's
  stored deployed hash is not authoritative after rollback.
- **Clean rollback before moving on.** When rollback is requested, fully restore state and confirm before proceeding with new work.
- `Bootloader too old for OTA rollback` requires one serial USB factory flash;
  an OTA upload does not update the bootloader.
- ESPHome's native guard (`>=2026.8.0`) confirms the app image on any orderly
  `deep_sleep.enter`, so a short measurement cycle is no longer misclassified as
  a failed OTA boot; `smart_plant_core.yaml` calls
  `safe_mode.mark_successful` again before sleep (redundant and harmless on
  `>=2026.8.0`; `infra-3rr.47` retired it, restored by the upstream sync
  `infra-3rr.78`).
- OTA detection: `nc -z -w1 <ip> 3232` — ICMP ping is unreliable on ESP32.
- Flash: `docker exec u-home-automation-esphome esphome upload /config/<device>.yaml --device <ip>`
