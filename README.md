# Rafał Sypniewski | CAE & Simulation Portfolio

Mechanical Engineer specializing in Finite Element Analysis, verification of simulation results and Python automation of engineering workflows.

* **Education:** MSc in Mechanical Engineering (specialization: Computer Science in Mechanical Engineering), AGH University of Krakow, 2026 — thesis awarded in the faculty's best master's thesis competition (2025/2026).
* **Current role:** Engineering Specialist at the Strata Mechanics Research Institute, Polish Academy of Sciences (IMG PAN) — technical design documentation, engineering calculation tools and Python data workflows.

---

## Tech Stack

* **Structural FEA:** Ansys Mechanical (incl. ACP composites), Abaqus (Standard), CalculiX (PrePoMax), MIDAS GTS NX (basic geotechnical analyses), HyperMesh (basics). Linear static analysis, composite layups.
* **CFD:** Ansys Fluent, OpenFOAM (blockMesh, snappyHexMesh, simpleFoam), RANS turbulence modelling (k-ω SST), ParaView, CFD-Post.
* **Coupled Physics & Verification:** One-way FSI (CFD-to-FEA pressure mapping), mesh-convergence and mesh-quality studies, cross-solver verification, Design of Experiments (DOE, response surface methodology).
* **Programming:** Python (Pandas, NumPy, Scikit-learn, XGBoost, PyTorch, Matplotlib), MATLAB (Numerical Solvers, Symbolic Math, Visualization), SQL, Linux (Ubuntu/WSL).
* **CAD:** NX (Siemens), Autodesk Fusion, SolidWorks, Inventor, FreeCAD.
* **Data Science:** Feature Engineering, Large-scale measurement data processing (Parquet), SQL-based RDBMS, GPU Acceleration (CUDA).

---

## Key Projects

| Project | Engineering & Technical Focus | Tech Stack | Resources |
| :--- | :--- | :--- | :--- |
| **Wind-Load FSI Analysis of a PV Structure** (BSc thesis) | One-way **Fluid-Structure Interaction**: pressure field from **Ansys Fluent** mapped onto a steel structure in **Ansys Mechanical**; linear static strength check (HMH, safety factor) under a 47 m/s gust, with mesh-convergence studies on both domains. | Ansys Fluent, Ansys Mechanical, SolidWorks | [Explore](./FSI_Solar/) |
| **High-Order FEM Thermal Solver** | Steady-state thermal solver built from scratch with **9-node quadrilateral elements** and manual **global stiffness matrix** assembly. Verified against Ansys with a relative error of **0.008%**. | MATLAB, Ansys Mechanical | [Explore](./FEM_Thermal_Solver/) |
| **Composite Bulkheads — AGH Solar Boat "Delta"** | Bulkhead geometry, placement and ply-by-ply **sandwich laminate** in **Ansys ACP**; CFD-based load cases with inertia relief and three design iterations, ending in the layup schedule for production. | Ansys ACP, Ansys Mechanical, SolidWorks | [Explore](./Composite_FEA_Bulkheads/) |
| **Engineering Data & ML Pipeline — TBM Ground Volume Loss** (MSc thesis) | End-to-end pipeline on real TBM telemetry and geodetic monitoring: SQL/Parquet ETL, $V_{loss}$ target reconstructed with 4 competing methods, feature engineering, and a Linear/Random Forest/XGBoost/LSTM benchmark. | Python, PostgreSQL, PyTorch | [Explore](./ML_TBM/) |
| **Open-Source FSI Workflow** | The same wind-load case rebuilt with **open-source tools only**: OpenFOAM (snappyHexMesh, simpleFoam, k-ω SST) on Linux with an 8-core MPI run, pressure mapped onto a **CalculiX** model, and a cross-check against the Ansys results. | OpenFOAM, CalculiX/PrePoMax, ParaView, FreeCAD | [Explore](./FSI_OpenSource/) |

--- 

**Contact:** rafaloficial@gmail.com | [LinkedIn Profile](https://www.linkedin.com/in/rafalsypniewski) | Kraków, PL
