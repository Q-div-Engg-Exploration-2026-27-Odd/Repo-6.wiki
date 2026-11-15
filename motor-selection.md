
# FOOD GRAIN SEGREGATION MACHINE – MOTOR SELECTION

This page contains the motor selection methodology and calculations for the Food Grain Segregation Machine. Motors are selected based on load, torque, RPM and power requirements.

## Project Overview

The Food Grain Segregation Machine is designed to:

- Feed grains through an input hopper.
- Transport grains using a conveyor belt.
- Separate grains using three vibrating mesh screens.
- Control grain flow using a servo motor.
- Collect stones, dust and grains in separate containers.

## Given Specifications

- Overall machine dimensions: 580 × 186 × 278 mm
- Conveyor roller diameter: 28 mm
- Conveyor roller radius: 0.014 m
- Grain load: 1 kg (assumed)
- Effective moving mass: 1.5 kg (assumed)
- Friction coefficient: 0.3 (assumed)
- Vibrating sieve dimensions: 160 × 110 × 85 mm
- Eccentric weight offset: 4 mm
- Supply voltage: 12V DC

---

## 1. Conveyor Movement Motor Selection

### Step 1: Load Calculation

Given:

m = 1.5 kg

g = 9.81 m/s²

F = m × g

F = 1.5 × 9.81

F = 14.715 N

### Step 2: Friction Force Calculation

Friction force = μ × m × g

F = 0.3 × 1.5 × 9.81

F = 4.41 N

### Step 3: Required Torque Calculation

Roller radius:

r = 0.014 m

T = F × r

T = 4.41 × 0.014

T = 0.0617 Nm

Including safety factor of 2:

T_required = 0.0617 × 2

T_required = 0.1234 Nm

### Step 4: RPM Selection

A 12V DC geared motor capable of delivering at least 0.2 Nm rated torque is proposed.

Selected speed = 30 RPM

### Step 5: Speed Verification

C = π × D

C = 3.14 × 0.028

C = 0.08792 m

Speed = (RPM × C) / 60

Speed = (30 × 0.08792) / 60

Speed = 0.04396 m/s

Conveyor motor selection based on torque: YES (subject to datasheet verification).

---

## 2. Vibrating Mesh Motor Selection

### Step 1: Force Estimation

Assumed specifications:

- Moving mass = 0.5 kg
- Vibration frequency = 20 Hz
- Vibration amplitude = 0.0005 m

Formula:

F = m × (2πf)² × A

F = 0.5 × (2 × 3.14 × 20)² × 0.0005

F ≈ 3.95 N

### Step 2: Motor Selection

A 12V DC eccentric vibration motor is proposed.

Preliminary vibration force = 3.95 N.

The actual vibration force must be verified using the motor's eccentric mass and RPM.

Vibrating motor selection: YES (subject to testing).

---

## 3. Servo Motor Selection

### Step 1: Force Calculation

Assumed specifications:

- Flap and grain mass = 0.1 kg
- Distance from shaft = 0.03 m

F = m × g

F = 0.1 × 9.81

F = 0.981 N

### Step 2: Torque Calculation

T = F × r

T = 0.981 × 0.03

T = 0.0294 Nm

Including safety factor of 2:

T_required = 0.0294 × 2

T_required = 0.0588 Nm

### Step 3: Servo Selection

A 5V servo motor with at least 0.1 Nm rated torque is proposed.

Servo motor selection based on torque: YES (subject to testing).

---

## 4. Power Requirement Calculation

### Step 1: Motor Power

Conveyor motor:

P = 12 × 1 = 12 W

Vibration motor:

P = 12 × 0.8 = 9.6 W

Servo motor:

P = 5 × 0.5 = 2.5 W

Arduino Uno:

P = 5 × 0.5 = 2.5 W

### Step 2: Total Power

Total power = 12 + 9.6 + 2.5 + 2.5

Total power = 26.6 W

### Step 3: Adapter Current

I = P / V

I = 26.6 / 12

I = 2.22 A

Including 25% safety margin:

I_required = 2.22 × 1.25

I_required = 2.78 A

Selected adapter = 12V, 5A.

---

## 5. Battery Selection

Assuming one hour of operation:

Battery capacity = Current × Time

Ah = 2.78 × 1

Ah = 2.78 Ah

Selected battery = 12V, 5Ah.

---

## 6. Final Power Supply Summary

| Parameter | Selected Specification |
|---|---|
| Total estimated power | 26.6 W |
| Adapter | 12V, 5A |
| Battery | 12V, 5Ah |
| Buck converter | 12V to 5V |
| Controller | Arduino Uno |
| Motor driver | 12V compatible motor driver |

---

## 7. Final Motor Selection Summary

| Motor Function | Motor Type | Required Torque / Force | Selected RPM |
|---|---|---|---|
| Conveyor movement | 12V DC geared motor | 0.2 Nm minimum | 30 RPM |
| Grain separation | 12V vibration motor | 3.95 N (estimated) | Datasheet dependent |
| Gate control | 5V servo motor | 0.1 Nm minimum | Position controlled |

---

## Conclusion

The Food Grain Segregation Machine uses three actuators for conveyor movement, grain separation and gate control. Motor selection is based on preliminary load, torque, vibration force and power calculations.

A 12V DC geared motor is proposed for conveyor movement, a 12V vibration motor for grain separation and a 5V servo motor for gate control.

A 12V, 5A adapter and 12V, 5Ah battery are proposed for the power supply. Final component selection will be confirmed through actual load testing and manufacturer datasheets.

|flowchart|
<img width="200" height="400" alt="WhatsApp Image 2026-11-15 at 8 15 19 PM" src="https://github.com/user-attachments/assets/366db670-d9cc-4866-9d83-d4f09ed322d0" />

