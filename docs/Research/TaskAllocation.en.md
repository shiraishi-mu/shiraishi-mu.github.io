# Task Allocation Mechanism of Ants

Social insects such as ants, bees, and termites divide work such as nest maintenance, foraging, and larval care.
No one in the colony assigns these tasks.
Even so, enough workers gather for the tasks that need doing as conditions change.

Understanding this mechanism helps explain the basic principles of collective behavior, and it can guide the design of flexible systems that do not depend on central control.

## Analysis of Task-Allocation Mechanisms Using Large-Scale Data

![When a tagged ant passes through the tube between the nest and the foraging arena, a reader logs the individual and the time](../img/research/rfid.en.svg)

We attach a tiny RFID tag to each *Camponotus japonicus* worker and automatically record which ant passed between the nest and the foraging arena, and when.
We measured five colonies of about 150 workers for about three months each on average, recording more than 170,000 passages in total.

The data revealed the following:

- **Workload is highly uneven**: a small number of workers accounted for much of the foraging traffic.
- **The ranking of active workers persists**: the order of workers by activity lasted for about a month and changed over several months.
- **Daily activity follows statistical regularities**: the total number of passages per day in a colony followed a log-normal distribution. Day-to-day changes in individual activity were well described by a simple process that multiplies the previous day's value by the exponential of a random number.

The shape of the uneven workload and the persistence of the ranking did not match the predictions of the fixed response threshold model, a leading theory of task allocation.
Comparison with real data tells us where the model needs to be improved.

## The Impact of Interaction Network Structure on Task Allocation

![With a weak stimulus only low-threshold ants work; with a strong stimulus high-threshold ants join in](../img/research/threshold.en.svg)

In the response threshold model, a worker starts a task when the "stimulus," which represents the need for that task, exceeds the worker's own "threshold."
Sensitive ants start first, and less sensitive ants join when more hands are needed, so the number of workers adjusts itself without a supervisor.

The basic model assumes that every ant senses the same stimulus.
Real ants, however, also gain information through contact with the nestmates they meet.
We therefore proposed the "network response threshold model," which includes connections among workers, and examined how the structure of those connections changes the spread of information and the distribution of workload.
The results indicate that communication among workers plays an essential role in allocating work.

We are now also working on experiments that examine how activity depends on location in the nest, and that track contacts between individuals in two dimensions.

## The Benefits of Uncertainty in Collective Foraging

Ants follow pheromone trails left by their nestmates to reach food, but they do not always follow them accurately.
Is this inaccuracy a disadvantage for the colony?

Using a mathematical model of foraging in *Lasius japonicus*, we found that a colony mixing ants that follow the trail faithfully with ants that tend to stray can collect food more efficiently when there are multiple food sites.
The best mixture depends on the feeding environment.

In experiments, we also confirmed that ants that reached food along a circular pheromone trail came to choose a shortcut on the way home.
This suggests that after feeding, ants switch their behavior and use information other than pheromones.

## Activity Rhythms and Interactions Among Individuals

Ants also have a roughly 24-hour activity rhythm, known as a circadian rhythm.
We observed *Camponotus japonicus* workers alone or in pairs in constant darkness for 14 days, and about 90% of them showed circadian rhythms.
The amplitude of the rhythm decayed on a time scale of about five days.

Ants collected from inside the nest tended to have less stable rhythms when observed alone.
This suggests that where an ant works, and its interactions with nestmates, influence its rhythm.

## Paper List

- H. Goko, O. Yamanaka, M. Shiraishi, H. Nishimori, *PLoS ONE*, 18(11), e0293455, 2023, [DOI: 10.1371/journal.pone.0293455](https://doi.org/10.1371/journal.pone.0293455)
- M. Shiraishi, O. Yamanaka, H. Nishimori, *Artif. Life Robotics*, 27, 743–750, 2022, [DOI: 10.1007/s10015-022-00791-6](https://doi.org/10.1007/s10015-022-00791-6)
- O. Yamanaka et al., *Front. Phys.*, 10, 896717, 2022, [DOI: 10.3389/fphy.2022.896717](https://doi.org/10.3389/fphy.2022.896717)
- M. Shiraishi, T. Odan, O. Yamanaka, H. Nishimori, *J. Robot. Mechatron.*, 33(3), 582–589, 2021, [DOI: 10.20965/jrm.2021.p0582](https://doi.org/10.20965/jrm.2021.p0582)
- O. Yamanaka, M. Shiraishi, A. Awazu, H. Nishimori, *Scientific Reports*, 9, 8845, 2019, [DOI: 10.1038/s41598-019-45367-w](https://doi.org/10.1038/s41598-019-45367-w)
- M. Shiraishi et al., *J. Theor. Biol.*, 465, 7–16, 2019, [DOI: 10.1016/j.jtbi.2019.01.002](https://doi.org/10.1016/j.jtbi.2019.01.002)
