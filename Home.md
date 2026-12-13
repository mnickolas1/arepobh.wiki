# Jet model

AREPO fork used for [Maragkakis et al. (2026)](https://doi.org/10.1093/mnras/stag368). 

## Branches

| Branch | Contents |
|---|---|
| `public` | unmodified public AREPO — the default branch, no jet model |
| `jets` | the jet model as run in the paper |
| `jets1` | variant |
| `jets_improvements` | later development |

## Where it lives

| Path | Contents |
|---|---|
| `src/blackholes/bh_virtual_particles.c` | creation and launch of the virtual particles that carry the jet |
| `src/blackholes/bh_feedback.c` | coupling of their mass, momentum and energy to the gas |
| `src/blackholes/bh_density.c` | neighbourhood search, weighted to a target neighbour mass |
| `src/blackholes/bh_update.c`, `bh_proto.h` | black hole bookkeeping and prototypes |

## Config options

```
MOMENTUM_JET, THERMAL_JET, ENERGY_JET         what the jet injects
```

## Parameters

| Parameter | Paper value | Meaning |
|---|---|---|
| `JetPower` | 5e45 | erg/s |
| `JetVelocity` | 4e4 | km/s |
| `JetParticleMass` | 0.04 | 10^6 solar masses per virtual particle |
| `BhDesNgbMass` | 10 | target neighbour mass for deposition |
| `BhMaxNgbMassDeviation` | 2 | tolerance on it |
