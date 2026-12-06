# Programmable quantum simulators with Rydberg neutral-atom arrays: deterministic tweezer assembly, Rydberg-blockade long-range interactions and reconfigurable many-body spin models

- Date: 2026-12-06 18:08 (Asia/Shanghai)
- Field: Physics
- Status: Open — formal statement, NOT proved

## Background

A Rydberg atom is a highly excited atom with principal quantum number n much larger than 1; its electric dipole, dipole-dipole interaction and radiative lifetime are strongly enhanced. The review literature states that the dipole-dipole interaction scales as n^4 and the radiative lifetime scales as n^3 (Saffman, Walker and Mølmer, Rev. Mod. Phys. 82, 2313–2363, 2010).

In an optical-tweezer array, cold neutral atoms are trapped, deterministically assembled and rearranged one by one. When atoms are coherently excited to Rydberg states, neighboring atoms form strong, coherent, long-range and switchable effective interactions through Rydberg blockade, mapping the array onto a tunable many-body quantum spin model (Browaeys and Lahaye, Nat. Phys. 16, 132–142, 2020).

Milestone experiment: Bernien et al. realized a programmable Ising-type quantum spin model with tunable interactions on a reconfigurable array of up to 51 atoms. They observed phase transitions into spatially ordered states that break various discrete symmetries, verified high-fidelity preparation of these states, and studied many-body dynamics across the transition, including robust persistent oscillations of the order after a rapid quench (Bernien et al., Nature 551, 579–584, 2017; teams from Harvard, MIT and Caltech).

The direction sits at the frontier of cold-atom quantum simulation and neutral-atom quantum technology, with high public research visibility. This topic focuses on the many-body quantum simulation platform and does not equate it with a general-purpose quantum computing route.

## Proposition

Core open problem: on a programmable Rydberg neutral-atom array, can deterministic atom assembly, site-resolved addressing control and Rydberg-blockade long-range interactions jointly realize reconfigurable many-body spin-model ordered phases and non-equilibrium dynamics that are reproducibly observable and verifiable against independent theoretical benchmarks.

The formal target is recorded as an open Lean 4 proposition stub in Topic.lean. Only the candidate statement (candidateStatement : Prop := True) is given; the proof goal is marked with sorry and is not completed.

## Expected Contribution

- Provide a clean, tunable, site-resolved experimental platform for strongly correlated, long-range-interacting and non-equilibrium many-body physics.
- Help test theoretical predictions of quantum phase transitions, critical dynamics (such as Kibble-Zurek-type mechanisms) and exotic quantum phases (such as spin-liquid-type models).
- Support the engineering evolution of neutral-atom quantum simulation, quantum sensing and metrology, and the neutral-atom quantum computing route.

## Limits and Risks

- Single-atom loading and assembly fidelity, atom loss, motional decoherence, finite Rydberg lifetime and population errors remain the main error sources.
- System size, single- and two-qubit gate and readout fidelity, and their relation to the classical simulability boundary are still evolving rapidly.
- This repository does not claim the direction has already won a Nobel Prize, nor does it constitute a prediction of such an award; no specific award title was confirmed in publicly verifiable sources, so no honor is listed.
- The cloud runtime has no Lean toolchain or Mathlib cache; lake build is not guaranteed to pass. The sorry in Topic.lean does not represent a completed proof.

## References

1. Bernien, H., Schwartz, S., Keesling, A., Levine, H., Omran, A., Pichler, H., Choi, S., Zibrov, A. S., Endres, M., Greiner, M., Vuletić, V., Lukin, M. D. "Probing many-body dynamics on a 51-atom quantum simulator." Nature 551, 579–584 (2017). DOI: 10.1038/nature24622. https://www.nature.com/articles/nature24622
2. Browaeys, A., Lahaye, T. "Many-body physics with individually controlled Rydberg atoms." Nature Physics 16, 132–142 (2020). DOI: 10.1038/s41567-019-0733-z. https://www.nature.com/articles/s41567-019-0733-z
3. Saffman, M., Walker, T. G., Mølmer, K. "Quantum information with Rydberg atoms." Reviews of Modern Physics 82, 2313–2363 (2010). DOI: 10.1103/RevModPhys.82.2313. https://arxiv.org/abs/0909.4777

## Repository Structure

- README.md: Chinese summary.
- README.en.md: English summary, aligned section by section with the Chinese version.
- Topic.lean: open Lean 4 proposition stub, namespace NobelDaily.
- lakefile.toml: Lake project configuration, lean_lib named NobelDaily.
- lean-toolchain: Lean 4 toolchain version.
- .gitignore: ignores build artifacts and manifest files.
- CHANGELOG.md: bilingual version changelog.

## License

Released under the Apache-2.0 license.

## Honesty Boundary

"Prize-worthy" is a topic-selection judgement based on public research visibility, impact and prior milestone work. It is not an award prediction and does not claim original research output for this repository. The cloud has no Lean toolchain or Mathlib cache, so build passage is not guaranteed; sorry does not mean a completed proof. This repository stores or commits no credentials, tokens or passwords.
