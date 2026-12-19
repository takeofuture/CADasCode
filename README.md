# CAD as Code

## Reproducible Parametric 3D Design with Python and AI-Assisted Drawing Interpretation

This repository explores reproducible, parametric 3D design using Python,
open-source CAD tools, engineering simulations, and AI-assisted CAD generation.

The project demonstrates how Python can connect CAD modeling, geometry
validation, numerical simulation, and AI-assisted engineering workflows.

## 🎤 Presentations

### PyData Global 2026
**December 10, 2026 | English**

**CAD as Code: Reproducible Parametric 3D Design with Python**

- [Official Presentation Page](https://pretalx.com/pydata-global-2026/talk/EMVWCF/)
- [YouTube Recording](https://www.youtube.com/watch?v=aytH6uxYiG0&list=PLJheqEThiVU4&index=19&t=2s)

### DLHACK
**December 14, 2026 | Japanese**

**CAD as Code: Reproducible Parametric 3D Design with Python and AI-Assisted Drawing Interpretation**

An extended version of the PyData Global 2026 presentation, with additional
research and experiments focusing on deep learning, vision-language models,
and automated CAD generation from engineering drawings.

Additional topics include:

- Recent advances in AI-driven CAD generation (2025–2026)
- Engineering drawing interpretation using vision-language models
- CAD code generation using general-purpose AI models
- Ortho2CAD architecture and training methodology
- Supervised fine-tuning (SFT) and reinforcement learning (RL)
- Inference experiments using published Ortho2CAD checkpoints
- Geometric accuracy and dimensional validation
- Missing information detection and clarification workflows
- The limitations of prompt engineering in CAD reconstruction

## 📺 Presentation Materials

| Resource | Link |
|---|---|
| Presentation Slides | [Speaker Deck](https://speakerdeck.com/takeofuture/cadascode) |
| PyData Global 2026 Recording | [YouTube](https://www.youtube.com/watch?v=aytH6uxYiG0) |
| PyData Global 2026 Session | [Official Program](https://pretalx.com/pydata-global-2026/talk/EMVWCF/) |

The presentation slides are in English. The DLHACK presentation was
delivered in Japanese.

## 🎯 Project Objectives

- Create reproducible and parameterized 3D CAD models using Python.
- Manage engineering designs through source code and version control.
- Automate CAD generation and batch processing.
- Integrate CAD modeling with engineering simulations.
- Explore AI-assisted CAD generation from natural language and engineering drawings.
- Evaluate the geometric and dimensional accuracy of AI-generated models.
- Develop human-in-the-loop workflows for reliable engineering design.

## 🛠️ Technologies

### CAD and 3D Modeling

| Tool | Purpose |
|---|---|
| [build123d](https://github.com/gumyr/build123d) | Python-based parametric CAD modeling |
| [CadQuery](https://github.com/CadQuery/cadquery) | Script-based solid modeling |
| [FreeCAD](https://www.freecad.org/) | Open-source CAD, visualization, and validation |

### Engineering Simulation

| Tool | Purpose |
|---|---|
| [Gmsh](https://gmsh.info/) | Mesh generation |
| [scikit-fem](https://github.com/kinnala/scikit-fem) | Finite element analysis |
| [CalculiX](https://www.calculix.de/) | Structural analysis |
| [OpenFOAM](https://openfoam.org/) | Computational fluid dynamics |
| [SciPy](https://scipy.org/) | Numerical computation and eigenvalue analysis |
| [Plotly](https://plotly.com/python/) | Interactive visualization |

### AI and Deep Learning

| Technology | Purpose |
|---|---|
| OpenAI Responses API | AI-assisted drawing interpretation and code generation |
| Qwen3-VL | Vision-language modeling |
| Qwen3-Coder | Local code generation |
| Ortho2CAD | Engineering drawing-to-CAD reconstruction |
| RAG | Retrieval of CAD documentation and code examples |
| MCP | Tool execution, measurement, and validation |

## 📐 Examples and Experiments

### 1. Parametric CAD Modeling

- Creating 3D models entirely from Python
- Sketching, extrusion, filleting, and Boolean operations
- Parameter-driven design modifications
- STEP and STL export
- Batch generation of design variants

### 2. Structural Analysis

- Finite element analysis (FEA)
- Stress and displacement visualization
- Comparison of reinforced and unreinforced brackets
- Automated CAD-to-FEA workflows

### 3. Computational Fluid Dynamics

- Simplified train geometry generation
- Flat-front and streamlined design comparison
- Airflow simulations using OpenFOAM
- Pressure distribution and aerodynamic drag analysis

### 4. Vibration and Structural Dynamics

- Natural frequency analysis
- Vibration mode visualization
- Forced vibration simulations
- Evaluation of structural reinforcement

### 5. AI-Assisted CAD Generation

Three input scenarios are explored:

- Natural language prompts
- Existing CAD files (STEP/STL) with modification instructions
- Engineering drawings interpreted by vision-language models

The workflow also explores how AI agents can identify missing information,
document assumptions, request clarification, generate Python code,
and validate the resulting geometry.

## 🤖 Ortho2CAD Experiments

Additional inference experiments were conducted using publicly available
Ortho2CAD models and datasets.

### Resources

- [Ortho2CAD — GitHub](https://github.com/AdityaJoglekar/Ortho2CAD)
- [Research Paper — arXiv](https://arxiv.org/abs/2607.08891)
- [Orthographic Drawings Dataset](https://huggingface.co/datasets/AdityaJoglekar/Ortho2CAD_Orthographic_Drawings)
- [SFT and RL Model Checkpoints](https://huggingface.co/AdityaJoglekar/Ortho2CAD_SFT_RL)

### Experimental Environment

| Component | Configuration |
|---|---|
| Platform | AWS EC2 |
| GPU | NVIDIA A10G |
| Operating System | Ubuntu 24.04 |
| Python (Inference) | 3.10.19 |
| PyTorch | 2.6.0 + CUDA 12.4 |
| Transformers | 4.57.1 |
| Base Model | Qwen3-VL-8B-Instruct |
| Precision | BF16 |
| CadQuery | 2.5.2 |
| Experiment Type | Inference only |

### Preliminary Results

Five Fusion 360 engineering drawings were evaluated using two published
model checkpoints. Each drawing was processed once per checkpoint.

| Metric | SFT | SFT + RL |
|---|---:|---:|
| Number of drawings | 5 | 5 |
| Python syntax checks passed | 5/5 | 5/5 |
| Successful STEP generation | 4/5 | 5/5 |
| Average inference time | 47.59 s | 34.07 s |

These results represent small-scale independent experiments.
They are not a reproduction of the full benchmark reported in the paper.

### Additional Experiments

- Comparison of generated and reference STEP models
- Inspection of intermediate modeling operations
- Evaluation of dimensional and geometric discrepancies
- Reference-assisted clarification using general-purpose AI
- Re-evaluation of Ortho2CAD with detailed dimensional prompts

### Key Observations

- Successful code execution does not guarantee geometric accuracy.
- Engineering drawings may contain insufficient dimensional information.
- AI-generated assumptions should be explicitly documented.
- Providing additional dimensions through prompts does not always
  improve reconstruction accuracy.
- Reliable CAD generation requires geometric validation and
  carefully designed workflows.

## 💡 Key Takeaways

**CAD as Code makes engineering design reproducible.**

Python enables reusable, parameterized, and version-controlled designs.

**Python connects design, simulation, and automation.**

Open-source tools enable integrated workflows from CAD generation
to engineering analysis.

**AI can accelerate CAD development.**

Both general-purpose and CAD-specific AI models can generate CAD code
from engineering drawings.

**Missing information must be identified and resolved.**

Reliable engineering workflows require explicit assumptions,
clarification, and independent validation.

**Human verification remains essential.**

Generated designs should be checked for dimensional accuracy,
geometric correctness, and physical functionality.

## 🚀 Future Work

- Automated detection and clarification of missing design information
- Iterative code generation, execution, validation, and correction
- Dimension-aware training and reinforcement learning
- Quantitative evaluation using 3D IoU and Chamfer distance
- Controlled comparisons of general-purpose and CAD-specific AI models
- Complex geometries and multi-part assemblies
- Integration with engineering simulation and optimization
- Physical validation through 3D printing and CNC machining

## 👤 Author

**Takeo Shibata**

- [GitHub](https://github.com/takeofuture)
- [LinkedIn](https://www.linkedin.com/in/takeofuture/)
- [Speaker Deck](https://speakerdeck.com/takeofuture)
- [DEV Community](https://dev.to/takeofuture)

## Disclaimer

This repository is intended for educational, experimental, and research
purposes. AI-generated CAD models and simulation results should be
independently verified before use in manufacturing or safety-critical
engineering applications.

---

**From engineering drawings to physical parts — AI-assisted,
reproducible, and human-verified.**

## 📄 License

The original source code and Jupyter notebooks in this repository
are released under the [MIT License](LICENSE).

Copyright (c) 2026 Takeo Shibata

You are welcome to use, modify, and redistribute the code for
educational, research, personal, and commercial purposes,
subject to the terms of the MIT License.

Third-party libraries, datasets, pretrained models, research papers,
and external resources remain subject to their respective licenses.

Presentation slides, videos, and other media are excluded from
the MIT License unless otherwise explicitly stated.
