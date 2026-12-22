# Collective Dynamics of Self-Propelled Particle Systems

Flocks of birds and schools of fish turn all at once without colliding, moving as if they were a single creature.
To understand such collective motion, we use **self-propelled particle (SPP) models**, which treat each individual as a particle that moves on its own.
Each particle follows simple rules: it tries to keep its own speed while being attracted to, or avoiding, the particles around it.

## Patterns of collective motion

![Schematic of marching in one direction, rotating in a ring, and swarming with mixed directions](../img/research/spp.en.svg)

Even particles with simple rules produce diverse patterns when they gather.
In the two-dimensional model we studied, three states appeared:

- **Marching**: everyone moves in nearly the same direction
- **Rotating**: the group circles as a ring
- **Swarming**: directions stay mixed, but the group holds together

The group does not always settle into one of these states. They can alternate irregularly over time.

## Measuring the stability of a swarm with Lyapunov analysis

To study how stable each state is and how the group switches between states, we use **Lyapunov exponents**.
A Lyapunov exponent describes how quickly a tiny difference grows or shrinks over time, and it is widely used in the study of chaos.

This analysis lets us explain the stability of the marching, rotating, and swarming states in connection with the motion of individuals.
It captures the internal dynamical structure of a swarm, which cannot be seen from its outward motion alone.

## How individual differences affect the group

Individuals in a real group are not all alike.
We also study how the response of the whole group changes when individuals differ in how readily they respond to their surroundings.
Our earlier work includes dynamical models of homing pigeons returning to their loft as a flock.

## Paper List

- M. Shiraishi, Y. Aizawa, *J. Phys. Soc. Jpn.*, 84, 054002, 2015, [DOI: 10.7566/JPSJ.84.054002](https://doi.org/10.7566/JPSJ.84.054002)
- M. Shiraishi, Y. Aizawa, Report of the Waseda Research Institute for Science and Engineering (早稲田大学理工学術院総合研究所 理工研報告特集号), special issue 11, 171–173, 2015
- M. Shiraishi, Y. Aizawa, *SICE Annual Conference 2014*, 866–871, 2014, [DOI: 10.1109/SICE.2014.6935230](https://doi.org/10.1109/SICE.2014.6935230)
