Perfect — here is a **clean, corrected, EMOD‑faithful TB model** with:

* **LATENT_FAST / LATENT_SLOW**
* **Single ACTIVE state**
* Clear **fast vs slow progression logic**
* Explicit **tracking + visualization** to verify behavior
* Idiomatic LASER usage (no premature state access)

This version directly addresses your conceptual correction and will let you *visually verify* that fast progressors activate earlier and slow progressors later.

---

# ✅ **TB Model in LASER (Correct Fast/Slow Latency Structure)**

Save as `tb_laser_fast_slow.py`

---

## 🧠 Model Structure

```
SUSCEPTIBLE
   ↓ infection
LATENT_FAST  ──(fast rate)──┐
LATENT_SLOW  ──(slow rate)──┼──> ACTIVE ──> RECOVERED
```

---

## 📦 Full Script

```python
#!/usr/bin/env python3

import numpy as np
import matplotlib.pyplot as plt
from enum import IntEnum

from laser.core import PropertySet
from laser.generic.model import Model
from laser.generic.components import Susceptible
from laser.core.utils import grid


# ============================================================
# TB States
# ============================================================

class TBState(IntEnum):
    SUSCEPTIBLE = 0
    LATENT_FAST = 1
    LATENT_SLOW = 2
    ACTIVE = 3
    RECOVERED = 4


# ============================================================
# TB Component
# ============================================================

class TBComponent:
    def __init__(self, model):
        self.model = model
        p = model.params
        self.seeded = False

        nt = p.nticks

        # Tracking
        self.new_infections = np.zeros(nt, dtype=np.int32)
        self.new_active_fast = np.zeros(nt, dtype=np.int32)
        self.new_active_slow = np.zeros(nt, dtype=np.int32)

        self.latent_fast_prev = np.zeros(nt, dtype=np.int32)
        self.latent_slow_prev = np.zeros(nt, dtype=np.int32)
        self.active_prev = np.zeros(nt, dtype=np.int32)
        self.recovered_prev = np.zeros(nt, dtype=np.int32)

    def step(self, tick):
        people = self.model.people
        p = self.model.params
        n = people.count

        # ----------------------------------------------------
        # Seed initial latent infections (after Susceptible)
        # ----------------------------------------------------
        if not self.seeded:
            idx = np.random.choice(n, size=p.initial_latent, replace=False)
            fast = np.random.rand(p.initial_latent) < p.fraction_fast
            people.state[idx[fast]] = TBState.LATENT_FAST
            people.state[idx[~fast]] = TBState.LATENT_SLOW
            self.seeded = True

        # ----------------------------------------------------
        # Transmission: S → Latent
        # ----------------------------------------------------
        active = people.state == TBState.ACTIVE
        I = active.sum()
        lam = p.beta * I / n

        susceptible = people.state == TBState.SUSCEPTIBLE
        infected = susceptible & (np.random.rand(n) < lam)

        # Split new infections into fast/slow latent
        new_idx = np.where(infected)[0]
        fast = np.random.rand(len(new_idx)) < p.fraction_fast

        people.state[new_idx[fast]] = TBState.LATENT_FAST
        people.state[new_idx[~fast]] = TBState.LATENT_SLOW
        self.new_infections[tick] = len(new_idx)

        # ----------------------------------------------------
        # Progression: Latent → Active
        # ----------------------------------------------------
        latent_fast = people.state == TBState.LATENT_FAST
        latent_slow = people.state == TBState.LATENT_SLOW

        prog_fast = latent_fast & (np.random.rand(n) < p.prog_fast)
        prog_slow = latent_slow & (np.random.rand(n) < p.prog_slow)

        people.state[prog_fast] = TBState.ACTIVE
        people.state[prog_slow] = TBState.ACTIVE

        self.new_active_fast[tick] = prog_fast.sum()
        self.new_active_slow[tick] = prog_slow.sum()

        # ----------------------------------------------------
        # Recovery: Active → Recovered
        # ----------------------------------------------------
        active = people.state == TBState.ACTIVE
        recover = active & (np.random.rand(n) < p.recovery_rate)
        people.state[recover] = TBState.RECOVERED

        # ----------------------------------------------------
        # Tracking prevalence
        # ----------------------------------------------------
        self.latent_fast_prev[tick] = (people.state == TBState.LATENT_FAST).sum()
        self.latent_slow_prev[tick] = (people.state == TBState.LATENT_SLOW).sum()
        self.active_prev[tick] = (people.state == TBState.ACTIVE).sum()
        self.recovered_prev[tick] = (people.state == TBState.RECOVERED).sum()


# ============================================================
# Main
# ============================================================

def main():
    params = PropertySet({
        "nticks": 365 * 10,
        "beta": 0.25,
        "fraction_fast": 0.2,
        "prog_fast": 1 / 90,      # ~3 months
        "prog_slow": 1 / 1800,   # ~5 years
        "recovery_rate": 1 / 180,
        "initial_latent": 20,
        "seed": 42,
    })

    np.random.seed(params.seed)

    scenario = grid(M=1, N=1, population_fn=lambda r, c: 10_000)
    scenario["S"] = scenario.population
    scenario["I"] = 0
    scenario["R"] = 0

    model = Model(scenario, params)
    tb = TBComponent(model)

    model.components = [
        Susceptible(model),
        tb,
    ]

    print("Running TB fast/slow latency model...")
    model.run()
    print("Done.")

    # ====================================================
    # Visualization
    # ====================================================
    t = np.arange(params.nticks)

    plt.figure(figsize=(12, 10))

    # Latent pools
    plt.subplot(3, 1, 1)
    plt.plot(t, tb.latent_fast_prev, label="Latent Fast", color="orange")
    plt.plot(t, tb.latent_slow_prev, label="Latent Slow", color="purple")
    plt.title("Latent TB Pools")
    plt.ylabel("People")
    plt.legend()
    plt.grid(True)

    # Activation
    plt.subplot(3, 1, 2)
    plt.plot(t, np.cumsum(tb.new_active_fast), label="Cumulative Fast → Active", color="orange")
    plt.plot(t, np.cumsum(tb.new_active_slow), label="Cumulative Slow → Active", color="purple")
    plt.title("Cumulative Progression to Active TB")
    plt.ylabel("People")
    plt.legend()
    plt.grid(True)

    # Active TB
    plt.subplot(3, 1, 3)
    plt.plot(t, tb.active_prev, label="Active TB", color="black")
    plt.title("Active TB Prevalence")
    plt.xlabel("Time (days)")
    plt.ylabel("People")
    plt.legend()
    plt.grid(True)

    plt.tight_layout()
    plt.show()

    print("Peak Active TB:", tb.active_prev.max())
    print("Fast peak day:", np.argmax(tb.new_active_fast))
    print("Slow peak day:", np.argmax(tb.new_active_slow))


if __name__ == "__main__":
    main()
```

---

## ✅ What This Lets You **Visually Verify**

You should now clearly observe:

### 🔹 Latent Pools

* **Latent Fast** rises and drains quickly
* **Latent Slow** accumulates and persists

### 🔹 Activation Timing

* Cumulative fast activations rise **early**
* Slow activations rise **gradually over years**

### 🔹 Active TB

* Early peak driven by fast progressors
* Long tail sustained by slow reactivation

This exactly matches **EMOD TB natural history** and standard TB epidemiology.

---

## 🧠 Next Natural Extensions

From here, the EMOD‑style roadmap is straightforward:

1. Add **presymptomatic active**
2. Add **smear status**
3. Add **diagnosis & treatment**
4. Add **HIV coinfection**
5. Add **age‑structured progression**

When you’re ready, say which one — this model is now *architecturally correct*.
