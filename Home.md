Get Started with S#
=======================

To get started with S#, read the [overview](Overview) that gives an introduction to S#,
its design goals and supported features. [Installation and setup](Installation-and-Setup)
explains how S# is installed and run, and what its hardware and software
[requirements](Prerequisites) are. Our S#-related [publications](Publications) and
[related work and tools](Related-Work-and-Tools) are listed as well.

- [Overview](Overview)
- [Prerequisites](Prerequisites)
- [Installation and Setup](Installation-and-Setup)
- [Publications](Publications)
- [Related Work and Tools](Related-Work-and-Tools)

Case Studies Modeled and Analyzed with S#
=========================================

There are several case studies in the S# repository that are used to design and evaluate
S#'s modeling and analysis features. The [pressure tank](Pressure-Tank-Case-Study) is the
running example used throughout the Wiki.

- [Pressure Tank](Pressure-Tank-Case-Study)
- [Radio-Controlled Railroad Crossing](Radio-Controlled-Railroad-Crossing-Case-Study)
- [Height Control](Height-Control-Case-Study)
- [Hemodialysis Machine](Hemodialysis-Machine-Case-Study)
- [Robot Cell](Robot-Cell-Case-Study)
- [Pill Production](Pill-Production-Case-Study)
- [ZNN System](ZNN-System-Case-Study)
- [Testing Hadoop](Testing-Hadoop-Case-Study)

Systematic Modeling of Safety-Critical Systems with S#
======================================================

S# provides a domain specific modeling language embedded into the C# programming language
and the .NET runtime environment. While S# models are represented as C# programs, they are
still models of the safety-critical systems to be analyzed; in particular, some parts of
those programs represent the physical environment, hardware components, hydraulic
subsystems, etc., none of which are software. S# models are closely related to SysML
blocks representing actual system [components](Components). [Faults](Fault-Modeling)
obviously an important concept in the context of safety analysis, can be conveniently
modeled. [Models](Models) are modular and can be flexibly composed.

- [Systematic Modeling](Systematic-Modeling-of-Safety-Critical-Systems)
- [Components](Components)
- [Fault Modeling](Fault-Modeling)
- [Models](Models)

Analyzing Safety-Critical Systems with S#
==================================================

S#'s model execution approach unifies model [simulations](Simulations), model tests,
visualizations, and fully exhaustive [model Checking](Model-Checking) by executing the S#
models in the exact same way with consistent semantics regardless of whether a simulation
is run or some formula is model checked. Standard C# tools like Visual Studio can be used
for model development and analysis; in particular, models can be debugged even while model
checking. Automated [safety analyses](Safety Analysis) and model checking in general are
highly efficient even despite the high level of expressiveness of S#'s modeling language.

- [Model Life-Cycle](Model-Life-Cycle)
- [Model Checking](Model-Checking)
- [Safety Analysis](Safety-Analysis)
- [Simulations](Simulations)
