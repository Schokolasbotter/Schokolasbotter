## Laurent Klein — Gameplay & AI Programmer

I write the systems that make a game world behave: agent AI, traversal mechanics, procedural
generation, and the tools designers use to tune them. **Unity / C#**, with C++ for the
lower-level work.

Before games I was a **high-voltage grid dispatcher** — a job where a bad decision takes a
region offline. I think about game systems the same way: understand the failure modes, make the
state observable, and give the people operating it controls they can trust.

**MSc Computer Games Programming**, Goldsmiths, University of London.

---

### 🎣 Featured — Fish AI for *The Lakelings*

My first professional role, at [Derailed Arts](https://www.laurentklein.net). I owned every
fish in the game end to end: movement, senses, decision-making, population control, and 3D
navigation through a volume of water.

The lake needed pathfinding that a NavMesh can't do, so I voxelised the water, weighted the
grid by proximity to terrain, and ran A\* through it. It hit 1–2 fps at full population, and I
spent the rest of that sprint getting it back — coroutine step-limiting, abandon-and-retry,
swim-while-computing.

The prototype was demoed at **Develop Brighton** and **Brilliant Indie Treasures**.

**→ [Read the full case study](https://schokolasbotter.github.io/case-studies/)**

---

### Selected work

| | |
|---|---|
| **Game AI & simulation** | [officeSimulation](https://github.com/Schokolasbotter/officeSimulation) — agents whose stat *priority order* is randomised, so no two behave alike · [blue-drifter-reimplementation](https://github.com/Schokolasbotter/blue-drifter-reimplementation) — guards that check before they commit |
| **Procedural generation** | [terrainGeneration](https://github.com/Schokolasbotter/terrainGeneration) — spectral synthesis vs Diamond-Square · [procedural-dungeon](https://github.com/Schokolasbotter/procedural-dungeon) — branching random walkers + bitmask autotiling |
| **Graphics / GPU** | [volumetric-smoke-raymarching](https://github.com/Schokolasbotter/volumetric-smoke-raymarching) — compute-shader ray marching through a voxel buffer, with GPU-generated Worley noise |
| **C++ / systems** | [juce-dj-application](https://github.com/Schokolasbotter/juce-dj-application) — dual-deck DJ app: real-time audio callbacks, waveform loop editing, crossfading · [CplusplusGameProject](https://github.com/Schokolasbotter/CplusplusGameProject) — physics written from scratch, no engine |
| **Mathematics** | [cubic-spline-interpolation](https://github.com/Schokolasbotter/cubic-spline-interpolation) — Bézier, Hermite, Catmull-Rom and B-spline, derived and implemented |
| **Shipped games** | [Afterlife](https://github.com/Schokolasbotter/Afterlife) — traversal abilities that spend a shared energy pool · [MrTrampoline](https://github.com/Schokolasbotter/MrTrampoline) — solo iOS arcade title · [CloneGunner](https://github.com/Schokolasbotter/CloneGunner-ScoreSpace-GameJam) — 7th place, ScoreSpace Jam #16 |

Every repository here has a README that says what was built, how, and what I'd do differently.
Where a project reimplements someone else's design, it says so.

---

### Links

**[Portfolio](https://www.laurentklein.net)** · **[LinkedIn](https://www.linkedin.com/in/laurentkleingamedev/)** · **[itch.io](https://schokolasbotter.itch.io)** · **[Case studies](https://schokolasbotter.github.io/case-studies/)**

Open to gameplay and AI programming roles.
