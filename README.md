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
- **Interactive Math, Calculus & 3D Graphing:** Explicit, implicit, polar, parametric sliders, shaded regions, tangent/normal lines, 3D surfaces (`z = f(x, y)`), marching-tetrahedra 3D implicit solids, and Platonic polyhedra.
- **Full Mobile & Tablet Support:** Responsive touch controls, long-press editors, and collapsible tool drawers for desktop and mobile Obsidian vaults.

---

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

### 6. Hydraulics — Rotating Fluid Vessel (`vessel[...]`)
````markdown
```graph
[700x380], z-10, 3d
vessel[D=1.2, H=2.0, h0=1.5, rpm=120, sg=1.0] -open | blue
```
````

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

````markdown
```graph
[700x380], z-5, 3d
z = sin(x) * cos(y) {-4<x<4, -4<y<4} | blue
```
````

````markdown
```graph
[700x380], z-6, 3d
icosahedron[3] -fill | purple
```
````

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
