# Projet 04 — Scheduler préemptif

## Contexte

Le scheduler décide quel processus a le droit d'utiliser le CPU à chaque instant.
Préemptif signifie que le noyau peut interrompre un processus à tout moment — sans
que le processus le demande — via le timer SysTick. C'est la différence entre un
OS coopératif (fragile, le processus peut monopoliser le CPU) et un OS préemptif (robuste).

**Cible** : STM32F411 — SysTick @ 1ms  
**Environnement** : `#![no_std]`, base des projets 01–03  
**Rôle** : Cœur temps réel du noyau

---

## Objectifs du projet

1. Implémenter un **scheduler round-robin** : chaque processus reçoit un quantum égal
2. Implémenter un **scheduler à priorités** : processus haute priorité passe en premier
3. Connecter le **SysTick** pour déclencher le context switch automatiquement
4. Implémenter **sleep(ms)** : bloquer un processus N ticks puis le réveiller
5. Mesurer la **latence de préemption** avec un GPIO toggle + logic analyzer

---

## Spécifications techniques

### Configuration SysTick

```rust
pub fn init_systick(reload: u32) {
    // reload = (SystemCoreClock / 1000) - 1 pour 1ms
    unsafe {
        write_volatile(SYST_RVR, reload);
        write_volatile(SYST_CVR, 0);
        write_volatile(SYST_CSR, 0b111); // enable + tickint + clksrc
    }
}

#[exception]
fn SysTick() {
    TICK_COUNT.fetch_add(1, Ordering::Relaxed);
    SCHEDULER.lock().tick();
}
```

### Scheduler

```rust
pub struct Scheduler {
    table:       ProcessTable,
    tick_count:  u32,
    quantum:     u32,   // ticks par processus (défaut : 10ms)
    ticks_used:  u32,   // ticks consommés par le processus actuel
}

impl Scheduler {
    /// Appelé à chaque SysTick — décide si on switch
    pub fn tick(&mut self) {
        self.tick_count += 1;
        self.ticks_used += 1;
        self.wake_sleeping_processes();
        if self.ticks_used >= self.quantum {
            self.ticks_used = 0;
            self.preempt();
        }
    }

    fn preempt(&mut self);
    fn next_ready(&self) -> Option<u8>;       // round-robin
    fn next_by_priority(&self) -> Option<u8>; // priorité stricte
    pub fn sleep(&mut self, pid: u8, ms: u32);
}
```

### Mesure de latence

```rust
// GPIO PA5 toggle au début du SysTick handler
// Mesurable avec logic analyzer : période = quantum × 2
fn SysTick() {
    pa5_toggle(); // début mesure
    scheduler.tick();
    pa5_toggle(); // fin mesure
}
```

---

## Livrables attendus

- [ ] `src/scheduler/round_robin.rs` : quantum égal
- [ ] `src/scheduler/priority.rs` : priorité stricte + aging (anti-starvation)
- [ ] `src/scheduler/mod.rs` : interface `Scheduler` unifiée
- [ ] SysTick handler connecté au scheduler
- [ ] Test : 3 processus, vérifier que chacun s'exécute dans l'ordre attendu
- [ ] Test : sleep(100ms) → processus bloqué exactement 100 ticks
- [ ] Mesure latence documentée (valeur cible < 10µs @ 100MHz)

---

## Critères de qualité

- Quantum configurable à la compilation (`const QUANTUM_MS: u32`)
- Anti-starvation : processus basse priorité reçoit au minimum 1 slot / 100 ticks
- Scheduler lock-free (pas de mutex dans le handler d'interruption)
- Pas de busy-wait — processus bloqué ne consomme aucun cycle CPU
