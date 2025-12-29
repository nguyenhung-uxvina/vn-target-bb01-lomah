# VN-TARGET-BB01 LOMAH

Acoustic hit detection system for naval training targets using contact piezoelectric vibration sensing.

## Overview

The BB-01 LOMAH (Location of Miss and Hit) system detects bullet impacts on floating steel targets and transmits results to a shore display for infantry rifle training exercises (Điều 124, Bài 3).

### Key Features

- **4-target detection** on catamaran platform
- **Contact piezoelectric sensing** - immune to wind/wave noise
- **<200ms latency** from impact to display
- **≤2% false positive rate** in sea state 2
- **500m+ LoRa communication** to shore
- **40+ hour runtime** on 12V 10Ah LiFePO4

## Architecture

```
Steel Target → ADXL345 Accelerometer → ESP32-S3 → LoRa → Shore Display
     ×4              ×4                   ×1        500m+      ×1
```

**Why contact sensing?**
- Standard LOMAH uses airborne acoustic detection (affected by wind/waves)
- Contact sensors measure steel vibration directly
- Completely immune to environmental noise
- One sensor per target = natural target discrimination

## Project Status

| Phase | Status | Duration | Budget |
|-------|--------|----------|--------|
| Phase 1: Core Detection PoC | 🔵 In Progress | 4 weeks | $150 |
| Phase 2: Multi-Target | ⚪ Planned | 4 weeks | $150 |
| Phase 3: Sea Trials | ⚪ Planned | 4 weeks | $375 |

## Quick Start

### Hardware Required (Phase 1)

- 1× ESP32-S3 DevKitC
- 1× ADXL345 accelerometer module
- 1× Steel plate (~3mm, similar to target)
- Breadboard and jumper wires

### Wiring

```
ADXL345    ESP32-S3
-------    --------
VCC    →   3.3V
GND    →   GND
SDA    →   GPIO8
SCL    →   GPIO9
```

### Build & Flash

```bash
# Using PlatformIO
pio run -t upload

# Monitor serial output
pio device monitor
```

## Documentation

- [Intervention Plan](docs/intervention-plan.md) - Full D-M-I-R analysis, leverage points, roadmap
- Phase 1 Issues: #1-#7

## Specifications

| Parameter | Requirement | Design Target |
|-----------|-------------|---------------|
| False Positive Rate | ≤2% | <1% |
| False Negative Rate | ≤2% | <1% |
| Detection Latency | ≤500ms | <200ms |
| Target Discrimination | 4 targets | 4 targets |
| Burst Fire | ≥3 shots/sec | 10 shots/sec |
| Runtime | 8+ hours | 40+ hours |
| Communication Range | 500m+ | 500m+ LoRa |
| Environmental | Sea state 2, Beaufort 4 | IP67 |

## License

MIT

## Acknowledgments

Designed using D-M-I-R (Diagnose-Model-Intervene-Reflect) systems analysis methodology.
