# BB-01 LOMAH Intervention Plan

## Project Overview

**Project**: VN-TARGET-BB01 LOMAH Naval Training Target
**Constraint**: Acoustic SNR in Marine Environment (Physical)
**Recommended Concept**: B - Contact Piezoelectric Vibration Detection
**VDI 2225 Score**: 3.55 / 4.0

---

## Leverage Point Analysis

### L10: Structure of Stocks & Flows (HIGHEST IMPACT)

**Current State**: MEMS microphones detect airborne sound, creating direct coupling between environmental noise and detection signal.

**Intervention**: Change sensing structure from airborne to contact vibration.

| Before | After |
|--------|-------|
| MEMS microphone in air | ADXL345 accelerometer ON steel target |
| Sound travels through air (includes noise) | Vibration travels through steel (excludes airborne noise) |
| Complex spatial processing | 1 sensor per target = trivial ID |

**Impact**: HIGH - Directly addresses binding constraint
**Difficulty**: LOW - Standard components, simple mounting

---

### L9: Delays in Feedback

**Problem**: No prototype exists - cannot tune algorithms without real data.

**Intervention**: Rapid prototyping to shorten feedback loops.

- Phase 1 prototype within 4 weeks
- Log ALL sensor data during testing
- OTA firmware updates for rapid iteration

**Impact**: HIGH - Unblocks learning loop
**Difficulty**: MEDIUM

---

### L7: Reinforcing Loops

**Blocked Loop (R3)**: Test -> Data -> Tune -> Better detection -> More testing

**Activation**: Build prototype to start generating real data.

**New Loop (R4)**: Training Data Accumulation
- Each exercise generates labeled data
- More data -> better algorithm -> more exercises

---

### L6: Information Flows

**Missing Information**:
- Actual vibration signature of bullet impact
- Platform noise floor in sea state 2
- Detection threshold vs FP trade-off curve

**Intervention**: Systematic measurement and data collection.

---

### L5: Rules

**Key Detection Rules**:
| Rule | Value | Rationale |
|------|-------|-----------|
| Threshold | Adaptive (X sigma above noise) | Fixed threshold fails with varying conditions |
| Refractory period | 100ms | Prevents ringing from counting as multiple hits |
| Minimum pulse width | 0.5ms | Filters electrical spikes |

---

## 3-Phase Implementation Roadmap

### Phase 1: Core Detection PoC (Month 1)

**Objective**: Demonstrate single-target bullet detection with contact sensor

**Deliverables**:
- Breadboard prototype with 1 ADXL345 + ESP32
- Basic detection firmware
- Lab test results with simulated impacts

**Success Criteria**:
- [ ] >95% detection rate for simulated impacts
- [ ] <5% false positive in lab
- [ ] <100ms detection latency

**Budget**: $150

---

### Phase 2: Multi-Target + Noise Rejection (Month 2)

**Objective**: 4-target system with burst fire handling

**Deliverables**:
- 4-sensor prototype on test rig
- LoRa communication to shore
- Burst fire discrimination (10 shots/sec)

**Success Criteria**:
- [ ] 4 targets correctly discriminated
- [ ] 3+ shots/sec burst handling
- [ ] <2% FP with simulated vibration

**Budget**: $150

---

### Phase 3: Integration + Sea Trials (Month 3)

**Objective**: Field-validated system ready for production

**Deliverables**:
- Waterproof integrated unit (IP67+)
- Sea trial results (min 100 shots)
- Production-ready BOM and assembly guide

**Success Criteria**:
- [ ] FP <= 2% in sea state 2
- [ ] FN <= 2% with live ammunition
- [ ] Latency <= 500ms
- [ ] 8+ hour operation

**Budget**: $375

---

## Budget Summary

| Phase | Cost |
|-------|------|
| Phase 1: Core Detection PoC | $150 |
| Phase 2: Multi-Target | $150 |
| Phase 3: Sea Trials | $375 |
| Contingency (20%) | $135 |
| **Total Development** | **$810** |
| Electronics BOM per unit | $274 |

---

## ROI Analysis

**Investment**: $810 development + $274 per unit

**Savings**:
- Manual scoring cost: $80/exercise (1 person x 4 hours x $20/hr)
- Annual exercises: 100
- Annual savings: $8,000

**Payback Period**: ~14 exercises (~7 weeks at 2/week)

**Strategic Value**:
- Standardized training assessment
- Data collection for program optimization
- Reduced range personnel
- Foundation for future smart targets

---

## Risks and Mitigations

| Risk | Probability | Mitigation |
|------|-------------|------------|
| Platform vibration couples to sensors | MEDIUM | Silicone isolation, adaptive threshold |
| ADXL345 bandwidth insufficient | LOW | Alternative: analog piezo + external ADC |
| Sea trial delayed by weather | MEDIUM | 2-week schedule window |
| Actual gunfire differs from simulation | MEDIUM | Lab test with actual ammo if possible |

---

## Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                    BB-01 LOMAH SYSTEM                            │
│                                                                  │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐            │
│  │Target 1 │  │Target 2 │  │Target 3 │  │Target 4 │            │
│  │  7e     │  │  7e     │  │  6c     │  │  #10    │            │
│  │ ┌─────┐ │  │ ┌─────┐ │  │ ┌─────┐ │  │ ┌─────┐ │            │
│  │ │ADXL │ │  │ │ADXL │ │  │ │ADXL │ │  │ │ADXL │ │            │
│  │ │345  │ │  │ │345  │ │  │ │345  │ │  │ │345  │ │            │
│  │ └──┬──┘ │  │ └──┬──┘ │  │ └──┬──┘ │  │ └──┬──┘ │            │
│  └────┼────┘  └────┼────┘  └────┼────┘  └────┼────┘            │
│       │            │            │            │                  │
│       └────────────┴─────┬──────┴────────────┘                  │
│                          │ I2C Bus                              │
│                    ┌─────┴─────┐                                │
│                    │  ESP32-S3 │                                │
│                    │ Detection │                                │
│                    │ Algorithm │                                │
│                    └─────┬─────┘                                │
│                          │                                      │
│              ┌───────────┼───────────┐                          │
│              │           │           │                          │
│         ┌────┴────┐ ┌────┴────┐ ┌────┴────┐                     │
│         │  LoRa   │ │  WiFi   │ │  LED    │                     │
│         │SX1276   │ │ (local) │ │Display  │                     │
│         └────┬────┘ └─────────┘ └─────────┘                     │
│              │                                                  │
│              │ 500m+ to shore                                   │
│              ▼                                                  │
│        ┌───────────┐                                            │
│        │  Shore    │                                            │
│        │  Display  │                                            │
│        └───────────┘                                            │
│                                                                  │
│  ┌─────────────────────┐                                        │
│  │ LiFePO4 12V 10Ah    │                                        │
│  │ Runtime: 40+ hours  │                                        │
│  └─────────────────────┘                                        │
└──────────────────────────────────────────────────────────────────┘
```

---

## Bill of Materials (Electronics)

| Item | Qty | Unit Cost | Total |
|------|-----|-----------|-------|
| ADXL345 accelerometer module | 4 | $5 | $20 |
| ESP32-S3 DevKit | 1 | $10 | $10 |
| LoRa SX1276 module | 2 | $8 | $16 |
| LiFePO4 12V 10Ah battery | 1 | $60 | $60 |
| DC-DC converter, charge controller | 1 | $15 | $15 |
| IP67 junction box | 1 | $20 | $20 |
| Potting compound, connectors | 1 | $30 | $30 |
| Shore receiver (ESP32 + display) | 1 | $40 | $40 |
| **Subtotal** | | | **$211** |
| Contingency (30%) | | | $63 |
| **Total** | | | **$274** |

---

*Generated by D-M-I-R Analysis System*
*Date: 2025-12-29*
