## 9.1 MOTOR SIZING CALCULATIONS

### Given Data

- Total Mass of System, **m = 0.7424 kg**
- Gravitational Acceleration, **g = 9.81 m/s²**
- Inclination Angle, **θ = 90°**

---

### Step 1: Calculation of Total Force

The total force acting on the system is given by:

**F = m × g**

F = 0.7424 × 9.81

F = 7.2829 N

**Total Force = 7.28 N**

---

### Step 2: Calculation of Inclined Force

Since the system is considered at an inclination angle of **90°**, the force acting along the incline is:

**Fi = F × sin θ**

Fi = 7.2829 × sin 90°

Fi = 7.2829 × 1

Fi = 7.2829 N

**Inclined Force = 7.28 N**

### Step 3: Calculation of Required Torque

Torque is given by:

**T = Fi × r**

T = 7.28 × 0.004

T = 0.0291 N·m

**Required Torque = 0.029 N·m**

---

### Step 4: Calculation of Rated Torque

Considering a design safety factor of 1.5,

**Rated Torque = Required Torque × Safety Factor**

Rated Torque = 0.029 × 1.5

Rated Torque = 0.0435 N·m

**Rated Torque = 0.044 N·m**

---

### Step 5: Motor Speed Selection

A geared DC motor operating at **60 RPM** is selected to provide smooth and controlled vertical movement of the lifting mechanism.

**Motor Speed = 60 RPM**

---

## Final Values

| Parameter | Value |
|------------|--------|
| Total Mass | 0.7424 kg |
| Total Force | 7.28 N |
| Required Torque | 0.029 N·m |
| Rated Torque | 0.044 N·m |
| Motor Speed | 60 RPM |

## Motor Selection

Based on the above calculations, a DC geared motor having:

- Rated Torque ≥ 0.044 N·m
- Speed ≈ 60 RPM
- Operating Voltage = 12 V

is suitable for driving the lead screw lifting mechanism.

## 9.2 ADAPTER SELECTION

### Power Requirement

The motor is powered using a DC adapter.

Adapter specifications:

- Output Voltage = 12 V DC
- Output Current = 1 A

---

### Power Calculation

Power supplied by the adapter is:

**P = V × I**

P = 12 × 1

P = 12 W

Therefore,

**Power Supplied = 12 W**

---

### Adapter Selection

The selected adapter provides:

- Input Voltage = 230 V AC
- Output Voltage = 12 V DC
- Output Current = 1 A
- Power Rating = 12 W

---

## Final Adapter Specification

| Parameter | Value |
|-----------|--------|
| Input Voltage | 230 V AC |
| Output Voltage | 12 V DC |
| Output Current | 1 A |
| Power Rating | 12 W |
| Adapter Type | DC Adapter |
| Suitability | Suitable |

### Selected Adapter

**12 V, 1 A DC Adapter**