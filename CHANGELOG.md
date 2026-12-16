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

## 2026-12-16 — Driver cleanup

- Removed temporary serial diagnostic instrumentation.
- Retained serial error handling and compilation improvements.
- Diagnostic implementation preserved in commit 5737488.
- USB cable replacement passed 3h 35m 36s of endurance testing.
- Cleaned driver passed runtime validation:
  front 9.93 Hz, rear 9.87 Hz, combined 9.80 Hz.
- Original USB cable remains the probable root cause.
- Previous instrumentation descriptions are historical.
