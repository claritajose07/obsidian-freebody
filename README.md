# FreeBody for Obsidian

**Interactive 2D/3D engineering free-body diagrams, structural analysis (NSCP 2015 RC & Steel), hydraulics, and math graphing inside Obsidian ```` ```graph ```` code blocks.**

Designed for civil engineering students, CE board exam reviewees, and structural practitioners who want live, interactive engineering diagrams and step-by-step calculations directly inside their Markdown notes.

---

## Features

- **2D & 3D Free-Body Diagrams (FBD):** Continuous beams, trusses, rigid frames, supports (`pin`, `roller`, `fixed`, `hinge`), moving loads, influence lines, and interactive drag-and-drop editing.
- **Structural Analysis & Design (NSCP 2015):**
  - **Beam Analysis (`beamload[...]`):** Automatic support reactions, Shear Force Diagrams (SFD), Bending Moment Diagrams (BMD), deflection, slope, influence lines, and moving load envelopes.
  - **Reinforced Concrete (`beam[...]`, `col[...]`, `footing[...]`):** Whitney stress block, shear & torsion stirrup design, 3D rebar cages, P-M interaction diagrams, and isolated/wall/combined footings.
  - **Structural Steel (`purlin[...]`, `conn[...]`):** Roof purlin biaxial bending (with sagrods and wind increase) and eccentric bolted/welded connections (in-plane & out-of-plane).
- **Hydraulics & Fluid Mechanics (`vessel[...]`):** Forced vortex paraboloids for open, closed, and conical rotating vessels in 2D and 3D.

https://github.com/user-attachments/assets/10594309-2585-4295-a4f1-5130d02405d0


- **Interactive Math, Calculus & 3D Graphing:** Explicit, implicit, polar, parametric sliders, shaded regions, tangent/normal lines, 3D surfaces (`z = f(x, y)`), marching-tetrahedra 3D implicit solids, and Platonic polyhedra.
- **Full Mobile & Tablet Support:** Responsive touch controls, long-press editors, and collapsible tool drawers for desktop and mobile Obsidian vaults.

---
## New Added (Latex -> Graph)

https://github.com/user-attachments/assets/12fe3cd5-1fe1-4649-b0c8-fcb03c32f40f<uuid>

## Sample Blocks

### 1. Animated Unit Circle & Trig Wave Generator
````markdown
```graph
[700x350], z-5, p(a/2,0)
a = pi [0, 4pi, 0.1]
b = (180a)/(pi)
(x--1.5)²+y²=1 | dynamic-3
(cos(b)-1.5, sin(b)) "" | blue
f(x) = cos(x) {0<x<a} | red
g(x) = sin(x) {0<x<a} | blue
(-sin(b)-1.5, cos(b)) "" | red
y = sin(b) {cos(b)-1.5<x<a} | gray-dash-0
y = cos(b) {-sin(b)-1.5<x<a} | gray-dash-0
(a, cos(b)) -right | red
(a, sin(b)) -right | blue
{f(x)<y<g(x)} {0<x<a} | red
{f(x)>y>g(x)} {0<x<a} | blue
pline[-1.5,0:-sin(b)-1.5,cos(b):a,cos(b)] | gray-dash-0
pline[-1.5,0,"":cos(b)-1.5,sin(b):a,sin(b)] | gray-dash-0
dim[0,-2 : a,-2]
```
````
<img  alt="FreeBody-2026-12-06T07-09-16" src="https://github.com/user-attachments/assets/f17a5aec-0ab1-4d0e-aa0a-6a49a2374faf" />


### 2. Continuous Beam Analysis — SFD, BMD, Deflection & Moving Loads (`beamload[...]`)
````markdown
```graph
[700x440], z-10
beamload[L=12, EI=35000] | blue
supports[pin(0), roller(8), roller(12)]
load[w(0, 8, 18), P(10, 45), M(4, -20)]
moving[P1(35, 0), P2(145, 4.3), P3(145, 8.6)]
```
````

<img alt="FreeBody-2026-12-06T14-59-17" src="https://github.com/user-attachments/assets/da9b2edf-b96e-4179-82fa-2b204a3d16fa" />

### 3. 2D Trusses & Rigid Frames (`truss[...]` / `frame[...]`)
````markdown
```graph
[700x380], z-10
truss[E=200000, A=1500] | blue
joints[J1(0, 0), J2(4, 0), J3(8, 0), J4(12, 0), J5(4, 3), J6(8, 3)]
members[J1-J2, J2-J3, J3-J4, J5-J6, J1-J5, J5-J2, J2-J6, J6-J3, J6-J4]
supports[pin(J1), roller(J4)]
load[P(J2, 30), P(J3, 30)]
```
````
*(Tip: Click the top-right **Truss / Frame** pill or replace `truss[...]` with `frame[E=200000, A=4500, I=85000000]` to analyze rigid frames with tension-side bending moment diagrams!)*

<img  alt="FreeBody-2026-12-06T15-10-22" src="https://github.com/user-attachments/assets/4951a1d3-48ec-44eb-a5f3-174bd506a4ae" />


### 4. NSCP 2015 Reinforced Concrete — Beam, Column & Footing
````markdown
```graph
[700x380], z-10
beam[350, 600, 4, 2, 20, 16, 60, 65, 40, fc=28, fy=415, fyt=275, Vu=240, Tu=25, ds=10, legs=4, L=6500, sup=continuous, bent=2] -fill | blue
```
````

````markdown
```graph
[700x380], z-10
col[450, 450, 3000, 3, 3, 20, 10, 150, 40, fc=28, fy=415, Pu=1850, Mu=210] -fill | green
```
````

````markdown
```graph
[700x380], z-10
footing[2400, 2400, 450, 400, 400, 600, 16, 150, 75, fc=21, fy=415, PD=650, PL=420, MD=45, ML=30, qa=180, Df=1.5] -fill | blue
```
````
<img  alt="FreeBody-2026-12-06T15-11-33" src="https://github.com/user-attachments/assets/8e8683d8-3ee5-4849-b70b-95c617616f83" />


### 5. Structural Steel — Roof Purlins & Eccentric Connections (`purlin[...]`, `conn[...]`)
````markdown
```graph
[700x360], z-10
purlin[200, 75, 2.5, Fy=248, L=6000, s=1000, slope=18.435, sagrods=2, loads="1.772@90@top@kPa; 0.071@90@center@kNm"] -c | blue
```
````

````markdown
```graph
[700x360], z-10
conn[rows=2, cols=3, pitch=80, gage=80, db=22, Fv=69, loads="50@220@120@-105"] -bolted | blue
```
````
<img  alt="FreeBody-2026-12-06T15-12-01" src="https://github.com/user-attachments/assets/a24627d1-25da-4290-9b0c-37035053b49f" />


### 6. Hydraulics — Rotating Fluid Vessel (`vessel[...]`)
````markdown
```graph
[700x380], z-10, 3d
vessel[D=1.2, H=2.0, h0=1.5, rpm=120, sg=1.0] -open | blue
```
````
<img  alt="FreeBody-2026-12-06T15-12-43" src="https://github.com/user-attachments/assets/de86ca5d-1126-4e45-ac39-79395ab4d978" />


### 7. Geometry, Vectors, Polar & 3D Surfaces / Solids
````markdown
```graph
[700x350], z-6, grid, poi
poly[0,0,"A" : 4,0,"B" : 2,3,"C"] -fill | green
circle[2, 1.5, 2.5] -dash | blue
vec[0,0 : 4,3] "F" -comp | red
dim[0,-0.6 : 4,-0.6] -below
```
````
<img  alt="FreeBody-2026-12-06T15-13-28" src="https://github.com/user-attachments/assets/5aa16506-2af0-4816-9dbf-5b592da54105" />

````markdown
```graph
[700x380], z-5, 3d
z = sin(x) * cos(y) {-4<x<4, -4<y<4} | blue
```
````
<img  alt="FreeBody-2026-12-06T15-22-28" src="https://github.com/user-attachments/assets/ef0d4965-1d28-4f72-b4f3-26fb7afba426" />


````markdown
```graph
[700x480], z-5, 3d, nogrid, nonumber, noxyaxis
# --- UPPER FACETED CRYSTAL CROWN ---
z = 4.0 - 1.35 * (abs(x + 0.25*y) + abs(0.85*y - 0.35*x) + 0.5*abs(abs(x + 0.25*y) - abs(0.85*y - 0.35*x))) {-2.1<x<2.1, -2.1<y<2.1} | #9333ea-1

# --- LOWER INVERTED CRYSTAL POINT ---
z = -3.4 + 1.55 * (abs(x + 0.25*y) + abs(0.85*y - 0.35*x) + 0.5*abs(abs(x + 0.25*y) - abs(0.85*y - 0.35*x))) {-1.8<x<1.8, -1.8<y<1.8} | #4c1d95-1
```
````
<img alt="FreeBody-2026-12-06T15-51-15" src="https://github.com/user-attachments/assets/ab4a0ec1-ae2f-43de-907c-e29ffe3c0a16" />



### Structures
````markdown
```graph
[850x520], z-12, 3d, nonumber, noxyaxis
# --- 1. SITE PLINTH, DRIVEWAY & REFLECTING LAP POOL ---
box[0, 0, -0.4, 22, 16, 0.4] -fill | #2b2d30-1
box[-3.5, -5.8, 0, 14, 3.2, 0.18] -fill | #f4f1ea-1
box[4.8, -5.6, 0.02, 7.2, 2.6, 0.16] -fill | #d97736-1
box[4.8, -5.6, 0.18, 6.8, 2.2, 0.05] -fill | #f4f1ea-0

# --- 2. GROUND FLOOR: DOUBLE-HEIGHT LIVING WING & GARAGE CORE ---
box[-4.5, 1.0, 0, 9.5, 6.8, 3.6] -fill | #f4f1ea-1
box[4.2, 1.5, 0, 6.4, 5.8, 3.4] -fill | #2b2d30-1
box[4.2, -1.42, 0.05, 5.2, 0.12, 2.6] -fill | #d97736-1

# --- 3. FLOOR-TO-CEILING MULLIONED GLASS & ENTRANCE PORTAL ---
box[-4.5, -2.42, 0.1, 8.6, 0.12, 3.3] -fill | #2b2d30-1
cylinder[-8.8, -2.35, 0, 0.08, 3.4] -fill | #2b2d30-1
cylinder[-6.0, -2.35, 0, 0.08, 3.4] -fill | #2b2d30-1
cylinder[-3.2, -2.35, 0, 0.08, 3.4] -fill | #2b2d30-1
cylinder[-0.4, -2.35, 0, 0.08, 3.4] -fill | #2b2d30-1
box[-1.2, -2.55, 0, 1.5, 0.25, 2.9] -fill | #d97736-2

# --- 4. CANTILEVERED SECOND FLOOR MASTER VOLUME & TERRACE ---
box[-1.8, 0.6, 3.6, 13.6, 7.6, 0.42] -fill | #2b2d30-1
box[-1.2, 0.8, 4.02, 11.8, 6.8, 3.2] -fill | #f4f1ea-1
box[-6.8, -1.8, 4.02, 3.8, 3.6, 2.9] -fill | #d97736-1

# --- 5. SECOND-FLOOR BALCONY GLASS RAILING & TIMBER LOUVERS ---
box[-5.2, -3.1, 4.02, 6.6, 0.08, 1.05] -fill | #f4f1ea-0
cylinder[-8.4, -3.1, 4.02, 0.05, 1.08] -fill | #2b2d30-0
cylinder[-5.2, -3.1, 4.02, 0.05, 1.08] -fill | #2b2d30-0
cylinder[-2.0, -3.1, 4.02, 0.05, 1.08] -fill | #2b2d30-0
box[1.8, -2.62, 4.15, 5.4, 0.14, 2.85] -fill | #d97736-1

# --- 6. ARCHITECTURAL BUTTERFLY / MONO-PITCH ROOF & CHIMNEY ---
box[-1.6, 0.6, 7.22, 14.4, 8.4, 0.35] -fill | #2b2d30-2
box[-6.8, -1.8, 6.92, 4.4, 4.2, 0.28] -fill | #2b2d30-1
box[3.4, 3.2, 7.57, 1.1, 1.1, 1.8] -fill | #2b2d30-1
box[3.4, 3.2, 9.37, 1.35, 1.35, 0.14] -fill | #d97736-1

# --- 7. EXTERIOR STAIR TREADS, PLANTERS & SCULPTURAL ACCENTS ---
box[-1.2, -3.1, 0.18, 1.8, 0.9, 0.18] -fill | #2b2d30-1
box[-1.2, -2.7, 0.36, 1.8, 0.6, 0.18] -fill | #2b2d30-1
cylinder[-9.6, -4.6, 0, 0.65, 0.45, 0.55] -fill | #d97736-1
sphere[-9.6, -4.6, 0.55, 0.62] -fill | #2b2d30-1
cylinder[9.4, -4.6, 0, 0.65, 0.45, 0.55] -fill | #d97736-1
sphere[9.4, -4.6, 0.55, 0.62] -fill | #2b2d30-1

```
````

<img  alt="FreeBody-2026-12-06T15-18-24" src="https://github.com/user-attachments/assets/77cd42da-9216-4b3c-820d-3fa371784c6c" />

````markdown
```graph
[840x560], z-15, 3d, nogrid, nonumber, noxyaxis
# --- 1. COBBLED PLAZA & STEPPED CATHEDRAL PARVIS ---
box[0, 0, -0.4, 24, 28, 0.4] -fill | #3b3632-1
box[0, -10.5, 0, 12.5, 3.2, 0.25] -fill | #e8dec8-1
box[0, -9.8, 0.25, 11.4, 2.2, 0.25] -fill | #e8dec8-1

# --- 2. CENTRAL NAVE, SIDE AISLES & TRANSEPT CROSSING ---
box[0, 1.5, 0.5, 7.6, 16.5, 6.8] -fill | #e8dec8-1
box[-5.1, 1.5, 0.5, 2.6, 15.0, 4.4] -fill | #e8dec8-1
box[5.1, 1.5, 0.5, 2.6, 15.0, 4.4] -fill | #e8dec8-1
box[0, 4.2, 0.5, 15.2, 5.4, 6.8] -fill | #e8dec8-1

# --- 3. TERRACOTTA GABLE ROOFS & APSE SEMI-DOME ---
prism[0, 1.5, 7.3, 4, 5.4, 0.2, 2.4] -fill | #a64b2a-1
prism[-5.1, 1.5, 4.9, 4, 2.0, 0.1, 1.1] -fill | #a64b2a-1
prism[5.1, 1.5, 4.9, 4, 2.0, 0.1, 1.1] -fill | #a64b2a-1
cylinder[0, 10.2, 0.5, 3.6, 6.4] -fill | #e8dec8-1
sphere[0, 10.2, 6.9, 3.55] -fill | #a64b2a-1

# --- 4. CROSSING DRUM, RENAISSANCE DOME, CUPOLA & CROSS ---
cylinder[0, 4.2, 7.3, 3.1, 2.2] -fill | #e8dec8-1
sphere[0, 4.2, 9.5, 3.05] -fill | #a64b2a-1
cylinder[0, 4.2, 12.4, 0.75, 1.3] -fill | #e8dec8-1
cone[0, 4.2, 13.7, 0.85, 1.1] -fill | #3b3632-1
box[0, 4.2, 14.8, 0.14, 0.14, 1.1] -fill | #3b3632-2
box[0, 4.2, 15.45, 0.65, 0.14, 0.14] -fill | #3b3632-2

# --- 5. GRAND BAROQUE FACADE, PORTICO COLUMNS & ROSE WINDOW ---
box[0, -6.9, 0.5, 8.2, 0.7, 8.4] -fill | #e8dec8-1
prism[0, -6.9, 8.9, 3, 4.7, 0.1, 2.2] -fill | #a64b2a-1
cylinder[-2.6, -7.45, 0.5, 0.24, 4.4] -fill | #e8dec8-1
cylinder[-1.2, -7.45, 0.5, 0.24, 4.4] -fill | #e8dec8-1
cylinder[1.2, -7.45, 0.5, 0.24, 4.4] -fill | #e8dec8-1
cylinder[2.6, -7.45, 0.5, 0.24, 4.4] -fill | #e8dec8-1
box[0, -7.35, 4.9, 6.2, 0.9, 0.45] -fill | #a64b2a-1
box[0, -7.25, 0.5, 1.8, 0.25, 3.2] -fill | #3b3632-1
cylinder[0, -7.28, 6.8, 1.15, 0.22] -fill | #3b3632-1
cylinder[0, -7.32, 6.8, 0.85, 0.24] -fill | #a64b2a-1

# --- 6. LEFT BELFRY BELL TOWER (3 TIERS + OCTAGONAL LANTERN & CROSS) ---
box[-5.4, -6.6, 0.5, 3.0, 3.0, 5.2] -fill | #e8dec8-1
box[-5.4, -6.6, 5.7, 3.3, 3.3, 0.3] -fill | #a64b2a-1
box[-5.4, -6.6, 6.0, 2.4, 2.4, 4.2] -fill | #e8dec8-1
box[-5.4, -6.6, 10.2, 2.7, 2.7, 0.28] -fill | #a64b2a-1
prism[-5.4, -6.6, 10.48, 8, 1.15, 2.6] -fill | #e8dec8-1
cone[-5.4, -6.6, 13.08, 1.28, 2.1] -fill | #a64b2a-1
box[-5.4, -6.6, 15.18, 0.12, 0.12, 0.9] -fill | #3b3632-2
box[-5.4, -6.6, 15.72, 0.52, 0.12, 0.12] -fill | #3b3632-2

# --- 7. RIGHT BELFRY BELL TOWER (3 TIERS + OCTAGONAL LANTERN & CROSS) ---
box[5.4, -6.6, 0.5, 3.0, 3.0, 5.2] -fill | #e8dec8-1
box[5.4, -6.6, 5.7, 3.3, 3.3, 0.3] -fill | #a64b2a-1
box[5.4, -6.6, 6.0, 2.4, 2.4, 4.2] -fill | #e8dec8-1
box[5.4, -6.6, 10.2, 2.7, 2.7, 0.28] -fill | #a64b2a-1
prism[5.4, -6.6, 10.48, 8, 1.15, 2.6] -fill | #e8dec8-1
cone[5.4, -6.6, 13.08, 1.28, 2.1] -fill | #a64b2a-1
box[5.4, -6.6, 15.18, 0.12, 0.12, 0.9] -fill | #3b3632-2
box[5.4, -6.6, 15.72, 0.52, 0.12, 0.12] -fill | #3b3632-2

# --- 8. SIDE BUTTRESS PIERS ALONG NAVE WALLS ---
box[-6.55, -2.5, 0.5, 0.55, 0.75, 4.6] -fill | #e8dec8-1
box[-6.55, 1.5, 0.5, 0.55, 0.75, 4.6] -fill | #e8dec8-1
box[-6.55, 5.5, 0.5, 0.55, 0.75, 4.6] -fill | #e8dec8-1
box[6.55, -2.5, 0.5, 0.55, 0.75, 4.6] -fill | #e8dec8-1
box[6.55, 1.5, 0.5, 0.55, 0.75, 4.6] -fill | #e8dec8-1
box[6.55, 5.5, 0.5, 0.55, 0.75, 4.6] -fill | #e8dec8-1
```
````
<img  alt="FreeBody-2026-12-06T15-18-51" src="https://github.com/user-attachments/assets/d47170b6-e5f5-4cf7-b379-4e58af4a295a" />

---

## Interactive Controls

- **Command Palette (`Ctrl/Cmd + P`):**
  - **Create graph (Interactive Builder)** — Visual GUI to build equations, shapes, beams, trusses, columns, footings, and 3D objects.
  - **Open graph gallery & presets** — Browse saved presets and vault diagrams.
  - **Create NSCP 2015 Structural Reference & Code Guide Note** — Generates a full interactive NSCP 2015 reference note in your vault.
- **Right-Click / Long-Press Any Element:** Edit equations, dimensions, nodes, beam loads, truss joints, or canvas grid/legend settings live with real-time preview.
- **Tools Drawer (Bottom-Right):** Toggle **Solution Steps**, **Code X-Ray**, **Failure Sim**, **Influence Lines**, and **Moving Load Envelopes**.

---

## Installation

### Manual Installation
1. Download `main.js`, `manifest.json`, and `styles.css` from the **Releases** section of this repository (`claritajose07/obsidian-freebody`).
2. Create a folder named `freebody` inside your vault's `.obsidian/plugins/` directory.
3. Place the three downloaded files inside `.obsidian/plugins/freebody/`.
4. Reload Obsidian, go to **Settings → Community plugins**, and enable **FreeBody**.

---

## Support FreeBody Development

If **FreeBody** helps with your engineering coursework, CE board review, or daily calculations, consider supporting ongoing updates:

- **Ko-fi:** `https://ko-fi.com`
- **PayPal:** `https://paypal.me`
- **GCash (Philippines):** Open **Settings → FreeBody → GCash** inside Obsidian to scan the InstaPay / GCash QR code or copy the account number in one tap.

---

## License

This project is licensed under the [MIT License](LICENSE).
