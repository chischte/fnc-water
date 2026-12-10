# Repository instructions

- Read `docs/PROJECT_SPEC.md` before planning or changing code. It is the current requirements baseline, not a validated electrical design.
- Use `docs/system-overview.svg` as a schematic reference only. The text specification wins if there is a conflict.
- Target Arduino Portenta Machine Control, 24V DC, Ethernet. Do not add ESP32/WiFi unless explicitly requested.
- Verify actual board revision, PlatformIO support, official Arduino libraries, pin mappings, output limits, pulse inputs and watchdog API before committing hardware bindings. Document sources and unresolved items. Do not invent pin numbers or silently turn proposals into requirements.
- Prefer modular, non-blocking C++ state machines, hardware abstraction, injectable clock, monotonic elapsed-time handling, bounded counters and explicit fault states. Keep networking out of the safety-critical loop.
- All valve outputs default OFF, enforce single consumer, independent limits and latched faults. Never resume interrupted filling automatically. The external timer is hardware, not a software substitute.
- Build host-side tests with mocked I/O before hardware tests. Include full tank, missing level signal, volume/time limit, flow mismatch, no flow, valve test failure, leakage alarm, stuck trigger, competing requests, rollover, reset and power-up. Test output invariants and sensor faults. No live valve actuation without explicit commissioning.
- Keep configurable values separate from code. Mark provisional values and open decisions. Update documentation when requirements change.
- German documentation: normal umlauts, use ss instead of sharp s. Code identifiers in English.

## SVG-Anschlusspläne

- Vor jeder Änderung an SVG-Anschlussplänen die Vorgaben in [docs/SVG_GUIDELINES.md](docs/SVG_GUIDELINES.md) lesen und befolgen. Sie gelten auch für docs/system-overview.svg.
- Spannungsangaben ohne Leerschlag zwischen Zahl und V schreiben, beispielsweise 24V DC, +24V und 0V. Bestätigte Sensor-Aderfarben beibehalten.
