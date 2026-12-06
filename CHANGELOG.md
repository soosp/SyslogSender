# Changelog

## [Unreleased]

## [0.2.4] - 2026-12-06

### Fixed

- ESP32: a message sent from the lwIP core's own context hung the whole
  network stack. A UDP send from a task waits for the TCP/IP thread to carry
  it out; sent from that thread — an lwIP callback such as the SNTP time-sync
  notification, a natural place to log "time synchronised" — it waited for
  itself, and the device stopped answering ping and every connection, with no
  error and no restart. Such a message is now dropped and counted in
  `dropped()`, as one the sender cannot take.

## [0.2.3] - 2026-12-05

### Fixed

- ESP8266 builds failed in `SyslogSender.cpp` ("missing binary operator before
  token \"(\""): the ESP32 core-version test was joined to `defined()` with
  `&&`, and the preprocessor parses `ESP_ARDUINO_VERSION_VAL(3, 0, 0)` even when
  `defined(ARDUINO_ARCH_ESP32)` is false — on ESP8266 that macro does not
  exist. The test is now nested inside the ESP32 branch.

## [0.2.2] - 2026-11-19

### Fixed

- The stack check called `pxTaskGetStackStart`, which ESP-IDF 6 deprecates
  (Arduino-ESP32 4.0.0 warns on every build): on ESP-IDF 5.3 and later it
  now calls its replacement, `xTaskGetStackStart`, and older cores keep the
  old call. Same value, no behavior change.

## [0.2.1] - 2026-10-10

### Fixed

- The stack check before forwarding measured from `__builtin_frame_address(0)`,
  which in code built without frame pointers is an arbitrary register value:
  the check could pass on a nearly full stack, and the forwarding overflowed
  it as before. It now measures from the address of a local variable.
- `SYSLOG_ESPLOG_STACK_RESERVE` raised to `2 * SYSLOG_SENDER_MAX_LEN + 2048`
  (3 kB by default): the forwarding path's deepest point is the timestamp's
  `snprintf`, whose newlib formatter frame alone is 1152 bytes, under both
  line buffers — about 2.6 kB in all.

## [0.2.0] - 2026-10-10

### Fixed

- The ESP_LOG hook overflowed the stack of the ESP-IDF event task
  (`sys_evt`, 2.5 kB on the Arduino core) when a network event was logged:
  the console output ran with the hook's line buffer already on the stack.
  On an ESP32-P4 the hardware stack guard turned this into a panic
  ("Stack protection fault") on every Ethernet link change.
  The console output now runs with only a small frame on the stack, and the
  forwarding half, with the buffers, is a separate function.

### Added

- `SYSLOG_ESPLOG_STACK_RESERVE` (default `2 * SYSLOG_SENDER_MAX_LEN + 1024`):
  a line is forwarded only if the logging task has that much stack free at
  the hook; otherwise it stays on the console and `SyslogEspLogHook::skipped()`
  counts it.

## [0.1.4] - 2026-10-06

### Added

- Add parts to README about unsuccessful DNS resolution of syslog target.

### Fixed

- Silence the `-Wextra` warning about mixed enumeration and integer operands
  of the severity conditional in the ESP_LOG hook

## [0.1.3] - 2026-09-12

### Changed

- The ESP_LOG hook reads the level letter from the format string and drops a
  line below either floor — the hook's or the sender's `minSeverity()` —
  before formatting it. A hook installed with `SEV_DEBUG` can therefore be
  governed at runtime by `setMinSeverity()` on the sender at no cost for
  the lines it does not forward.
- `end()` and the socket-opening `setEnabled(true)` take the send mutex on
  ESP32, so a reconfiguration from another task (a portal save) cannot pull
  the socket out from under a task that is mid-send.

## [0.1.2] - 2026-09-11

### Fixed

- Halved the stack a hooked log line costs on the logging task: the header
  is sanitised straight into the frame instead of through RFC-maximum
  temporaries, and the ESP_LOG hook sends by length out of its line buffer
  instead of copying it. A 4 kB task overflowed with 0.1.1; the README now
  states the budget.

### Added

- `send(severity, msgid, msg, len)` for text that sits inside a larger
  buffer and is not NUL-terminated.

## [0.1.1] - 2026-09-11

### Fixed

- `begin()` no longer opens the UDP socket or resolves an FQDN: both need the
  network stack, and `begin()` is typically called before the interface is
  up (on ESP32 this asserted inside lwIP). The socket opens on the first
  `setEnabled(true)`; `resolveTarget()` is for the network-up event.

## [0.1.0] - 2026-09-11

### Added

- Initial release: RFC 5424 over UDP for ESP32, ESP8266 and AVR; ESP32
  `ESP_LOG` hook (requires `USE_ESP_IDF_LOG`); host tests for framing,
  timestamps and line parsing.

[Unreleased]: https://github.com/soosp/SyslogSender/compare/0.2.4...HEAD
[0.2.4]: https://github.com/soosp/SyslogSender/compare/0.2.3...0.2.4
[0.2.3]: https://github.com/soosp/SyslogSender/compare/0.2.2...0.2.3
[0.2.2]: https://github.com/soosp/SyslogSender/compare/0.2.1...0.2.2
[0.2.1]: https://github.com/soosp/SyslogSender/compare/0.2.0...0.2.1
[0.2.0]: https://github.com/soosp/SyslogSender/compare/0.1.4...0.2.0
[0.1.4]: https://github.com/soosp/SyslogSender/compare/0.1.3...0.1.4
[0.1.3]: https://github.com/soosp/SyslogSender/compare/0.1.2...0.1.3
[0.1.2]: https://github.com/soosp/SyslogSender/compare/0.1.1...0.1.2
[0.1.1]: https://github.com/soosp/SyslogSender/compare/0.1.0...0.1.1
[0.1.0]: https://github.com/soosp/SyslogSender/releases/tag/0.1.0
