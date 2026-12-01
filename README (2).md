# CardioVortex 3D — Anatomical & Mathematical Heart Lab

An interactive single-page web laboratory visualizing intracardiac vortex dynamics, cardiac electrophysiology (SA node → AV node → Bundle of His → Purkinje fibers), coupled mitral/tricuspid valve mechanics, and geometric tensor analysis.

## Key Features
- **3D Interactive Heart Anatomy:** Proportionate upper auricles (atria) and lower ventricles (thick LV wall vs. thinner RV wall), animated bicuspid/tricuspid valve leaflets, anterior cutaway mode, epicardial mesh, and multi-input zoom (`+`, `-`, pinch, wheel, and anatomical focus presets).
- **Emergent 64×64 Fluid Solver:** Semi-Lagrangian advection and pressure projection with a draggable line-integral circulation loop ($\Gamma = \oint_C \mathbf{v} \cdot d\mathbf{r}$), peak Eulerian curl ($\omega_z$), and single-beat blood washout tracking.
- **Connected Mathematics:** Live diastolic aspect ratio ($L/D$ vs. Golden Ratio $\phi pprox 1.618$), $3 	imes 3$ myocardial deformation/torsion gradient tensor $\mathbf{F}$, outflow alignment dot product ($\hat{\mathbf{v}} \cdot \hat{\mathbf{u}}_{	ext{aorta}}$), and apex-anchored *Tribhuja* triangulation surface area surveying.
- **Slow-Motion & Synthesized Audio:** `0.05×`–`1.0×` playback speeds and Web Audio S1/S2 ("Lub-Dub") heart sound synthesis.

## Live Demo
Once GitHub Pages is enabled, your live URL will be:
`https://<your-github-username>.github.io/<your-repository-name>/`
