# Basic Model Train Controller

A controller for a DC model locomotive. The operator sets speed with a potentiometer, selects direction with a switch, and can stop the train instantly with an emergency stop button. Speed changes are ramped gradually so the train doesn't jerk.

---

## 1. Hardware Components

| Component | Example Part | Purpose |
|-----------|--------------|---------|
| Microcontroller | Arduino Uno or ESP32 | Reads inputs, runs control logic, outputs PWM |
| Motor driver | L298N or TB6612FNG (H-bridge) | Controls motor speed and direction from the track supply |
| Throttle | 10 kΩ potentiometer | Sets target speed (analog input) |
| Direction switch | SPDT toggle switch | Selects forward or reverse |
| Emergency stop | Latching red mushroom button | Immediately cuts motor drive |
| Status indicator | LEDs (green = running, red = stopped) | Shows the current state |
| Power supply | 12 V DC, 2 A | Powers the motor and driver |
| Track and locomotive | DC model train set | The load being controlled |

---

## 2. Pin Assignments (Arduino Uno example)

| Pin | Connected to | Direction |
|-----|--------------|-----------|
| A0 | Throttle potentiometer wiper | Input (analog) |
| D2 | Direction switch | Input (pull-up) |
| D3 | Emergency stop button | Input (interrupt, pull-up) |
| D5 (PWM) | Driver enable (ENA) | Output (speed) |
| D7 | Driver IN1 | Output (direction) |
| D8 | Driver IN2 | Output (direction) |
| D9 | Green LED | Output |
| D10 | Red LED | Output |

---

## 3. States

| State | Description |
|-------|-------------|
| **STOPPED** | Motor off. The throttle is ignored until the operator releases the stop. |
| **FORWARD** | Motor runs forward at the throttle speed. |
| **REVERSE** | Motor runs in reverse at the throttle speed. |
| **E_STOP** | Motor is cut off immediately and stays locked until the button is reset. |

### State Transition Diagram

```mermaid
stateDiagram-v2
    [*] --> STOPPED : Power on

    STOPPED --> FORWARD : Throttle > min AND dir = forward
    STOPPED --> REVERSE : Throttle > min AND dir = reverse
    FORWARD --> STOPPED : Throttle = 0
    REVERSE --> STOPPED : Throttle = 0
    FORWARD --> STOPPED : Direction changed (ramp down, 1 s pause)
    REVERSE --> STOPPED : Direction changed (ramp down, 1 s pause)

    FORWARD --> E_STOP : Emergency stop pressed
    REVERSE --> E_STOP : Emergency stop pressed
    E_STOP --> STOPPED : E-stop reset AND throttle = 0
```

### Transition Table

| From | To | Trigger | Action |
|------|----|---------|--------|
| STOPPED | FORWARD | Throttle above minimum and direction switch set to forward | Set IN1 high, IN2 low; ramp PWM up |
| STOPPED | REVERSE | Throttle above minimum and direction switch set to reverse | Set IN1 low, IN2 high; ramp PWM up |
| FORWARD or REVERSE | STOPPED | Throttle returned to zero | Ramp PWM down to zero |
| FORWARD or REVERSE | E_STOP | Emergency stop pressed (interrupt) | PWM to zero immediately, both direction pins low |
| FORWARD or REVERSE | STOPPED, then opposite | Direction switch changed while moving | Ramp down to zero, pause 1 s, then reverse |
| E_STOP | STOPPED | Emergency stop reset and throttle at zero | Clear the latch, enable the throttle |

**Key safety rule:** A direction change always passes through STOPPED. The controller never reverses a moving motor directly, since that can damage the gearbox and the driver.

---

## 4. Control Logic

Each loop cycle (about every 20 ms):

1. Read the throttle value (0 to 1023) and map it to a target PWM (0 to 255), capped at a safe maximum such as 200.
2. Read the direction switch.
3. If the state is E_STOP, keep the motor off and skip the rest.
4. If the target speed has changed, move the current PWM toward the target by a small step (for example, 2 units per cycle). This is the soft-start and soft-stop ramp.
5. Update the direction pins and LEDs to match the current state.

The emergency stop uses a hardware interrupt, so it works even when the main loop is busy.

---

## 5. Software Structure

```
setup():
    configure pins
    attach interrupt on E-stop pin -> onEmergencyStop()
    state = STOPPED
    currentPWM = 0

loop():
    target = map(analogRead(A0), 0, 1023, 0, MAX_PWM)
    dir = digitalRead(DIRECTION_PIN)

    if state == E_STOP:
        stopMotor()
        if E-stop reset and throttle == 0:
            state = STOPPED
        continue

    if target == 0:
        state = STOPPED
    else if state == STOPPED or dir changed:
        if dir changed while moving: ramp down, wait 1 s
        state = (dir == FORWARD) ? FORWARD : REVERSE

    rampTowards(target)
    applyDirection(state)
    updateLEDs(state)
    delay(20)

onEmergencyStop():
    state = E_STOP
    analogWrite(ENA, 0)
    digitalWrite(IN1, LOW); digitalWrite(IN2, LOW)
```

---

## 6. Safety Features

- **Emergency stop** with hardware interrupt, latched until manually reset
- **Soft start and stop** to reduce mechanical stress
- **Speed cap** (MAX_PWM) to prevent overspeed
- **Mandatory stop before reversing** to protect the motor and driver
- **Fuse** on the 12 V supply line to limit fault current

---

## 7. Testing Plan

1. **Unit test:** Confirm PWM output matches the throttle position using a multimeter.
2. **Direction test:** Confirm the train moves forward and reverse as selected, with no motion at zero throttle.
3. **Ramp test:** Confirm acceleration and braking are smooth, with no sudden jumps.
4. **Emergency stop test:** Press the button at full speed and confirm the motor stops within one loop cycle.
5. **Reset test:** Confirm the train does not restart until the E-stop is released and the throttle is at zero.
6. **Endurance test:** Run the train for 30 minutes and check the driver for overheating.

---

## 8. Possible Extensions

- Add a horn or lights controlled by a push button
- Use an OLED display to show speed and direction
- Add a Bluetooth or Wi-Fi app for wireless control (ESP32)
- Add current sensing to detect stalls or derailments

---

## Repository Contents

```
model-train-controller/
└── README.md    # Full controller design: hardware, pins, states, logic, safety, tests
```
