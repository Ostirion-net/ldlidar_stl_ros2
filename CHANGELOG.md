# OSTIRION Changelog

## Unreleased — 2026-12-15

Upstream baseline: bf668a8
Implementation commit: 5737488

### OST-LD-001 — Build compatibility

- Added explicit pthread.h inclusion in log_module.cpp.

### OST-LD-002 — Serial error handling

- Corrected pselect() error handling.
- Prevented read attempts following unsuccessful pselect() calls.

### OST-LD-003 — Serial diagnostics

- Added serial reception throughput monitoring.
- Added timeout, select error and read error counters.
- Added zero-byte and empty-read counters.
- Added reception loss and recovery notifications.
- Added periodic diagnostic reports at five-second intervals.

### Validation

- ROS 2 Jazzy compilation successful.
- Tested on OST25002 with dual LD19 sensors.
- Healthy front reception: approximately 19534 bytes/s.
- Healthy rear reception: approximately 19559 bytes/s.
- No serial errors observed during baseline monitoring.

### Known limitations

- Intermittent LiDAR timeout root cause remains unresolved.
- Automatic communication recovery is not implemented.
- Long-duration reliability validation remains pending.
