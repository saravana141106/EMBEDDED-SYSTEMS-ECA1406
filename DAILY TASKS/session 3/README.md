# Automatic Streetlight Controller

An embedded control system that switches a streetlight **ON** when it becomes dark and switches it **OFF** when sufficient daylight is detected.

---

## 1. States of the System

The streetlight controller has two states:

| State | Description |
|-------|-------------|
| **LIGHT_OFF** | The lamp is switched off. The controller monitors the light sensor and waits for darkness. |
| **LIGHT_ON** | The lamp is switched on. The controller monitors the light sensor and waits for sufficient daylight. |

---

## 2. State Transition Diagram (UML State Machine)

```mermaid
stateDiagram-v2
    [*] --> LIGHT_OFF : Power on (daylight assumed)

    LIGHT_OFF --> LIGHT_ON : Darkness detected<br/>(LDR value < DARK_THRESHOLD<br/>for DEBOUNCE time)
    LIGHT_ON --> LIGHT_OFF : Daylight detected<br/>(LDR value > DAY_THRESHOLD<br/>for DEBOUNCE time)

    LIGHT_OFF : Lamp OFF
    LIGHT_ON : Lamp ON
```

### Transition Table

| From | To | Trigger / Guard | Action |
|------|----|-----------------|--------|
| LIGHT_OFF | LIGHT_ON | Light level below `DARK_THRESHOLD` for the debounce period | Turn lamp ON (drive relay/MOSFET high) |
| LIGHT_ON | LIGHT_OFF | Light level above `DAY_THRESHOLD` for the debounce period | Turn lamp OFF (drive relay/MOSFET low) |

**Design note:** Two separate thresholds (`DARK_THRESHOLD` lower than `DAY_THRESHOLD`) create hysteresis. This prevents rapid flickering when the light level hovers near a single cutoff, such as at dusk or when a cloud passes.

---

## 3. Stages of Embedded Product Development

1. **Requirement Analysis:** Define the functional needs, such as turning the light on at darkness and off at daylight, along with constraints like sensor type, power source, and response time.
2. **Design:** Select the hardware (microcontroller, light-dependent resistor or photodiode, relay or MOSFET driver, power supply) and design the state machine, thresholds, and firmware architecture.
3. **Implementation:** Write and compile the firmware, assemble the circuit, and integrate the sensor and lamp driver.

*(Testing, deployment, and maintenance are further stages that follow these three.)*

---

## Repository Contents

```
streetlight-controller/
└── README.md    # Assignment answers, state diagram, and development stages
```
