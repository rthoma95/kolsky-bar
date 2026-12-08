# Kolsky bar (split Hopkinson pressure bar) simulator

An interactive, single-file simulation of a compressive Kolsky bar test. A striker hits the incident bar, and you can watch the incident, reflected and transmitted stress pulses travel along the bars. The page also shows the two strain-gauge signals, the specimen strain rate, a stress–strain curve that builds as the test runs, and the classic two-wave analysis worked out term by term:

- Incident pulse: σ_I = ½ ρ c₀ V, duration T = 2 L_st / c₀
- Strain rate: ε̇ = −2 c₀ ε_R / L_s
- Strain: ε = −(2 c₀ / L_s) ∫ ε_R dt
- Stress: σ = E (A_b / A_s) ε_T

You can change the striker velocity, striker length, bar material (maraging 350, Ti-6Al-4V or Al 7075-T6), specimen length and specimen yield strength.

## Assumptions

- The bars stay linear elastic and carry one-dimensional waves at c₀ = √(E/ρ). Geometric (Pochhammer–Chree) dispersion is not modelled.
- The striker is the same material and diameter as the bars, so the incident pulse is rectangular.
- The specimen is in stress equilibrium from first contact (ε_I + ε_R = ε_T). Friction and radial inertia are ignored.
- The specimen is an illustrative, rate-independent bilinear material (E = 200 GPa, plastic modulus 2 GPa, Ø 10 mm). **It is not measured data for any real alloy.**
- Geometry: bars Ø 19.05 mm. The incident bar is 1.5 m long with its gauge at mid-length. The transmission bar is 1.2 m long with its gauge 0.5 m from the specimen.

The sign convention is tension positive.

## References

- H. Kolsky (1949). An investigation of the mechanical properties of materials at very high rates of loading. *Proc. Phys. Soc. B* 62, 676.
- W. Chen and B. Song (2011). *Split Hopkinson (Kolsky) Bar: Design, Testing and Applications.* Springer.
- G.T. Gray III (2000). Classic split-Hopkinson pressure bar testing. *ASM Handbook* Vol. 8.
- Bar properties are typical handbook values. Aged maraging 350 is from MakeItFrom. Ti-6Al-4V and Al 7075-T6 are from ASM data sheets.

## Run it

Open `index.html` in any browser. It has no build step and no dependencies apart from Google Fonts.

Built by Reeba with help from Claude (Anthropic).
