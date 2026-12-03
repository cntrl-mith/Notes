---
aliases:
- 
draft: false
tags:
- Java
---
## What is a Model?
Simplification of Reality.
## Why Model?
- helps **visualise** the system
- allows us to specify the *structure* or *behaviour* of the system
- gives us a **template** that guides in constructing the system
- documents the decisions made
- better **understand** the system we're developing
- we cannot **comprehend** the system in its entirety otherwise

Modeling becomes ==more important== as the project becomes more complex, since a larger project is more difficult to intuitively understand.
### Software Teams Often Don't Model
Many software teams:
- start coding from project requirements
- work longer hours and create more code
- lack any planned architecture

These projects are ==doomed to fail==. Modeling is a common thread when it comes to successful projects.
## Model-Driven Architecture (MDA)
An **approach** to using models in software development.
It separates the **system's specifications** from the details of how the system utilises **platform capabilities**.

- Specify a system *independent* of the platform that supports it.
- Specify the platforms.
- Choose a particular platform for the system.
- Transforming the system specification into one for a particular platform.
## Four Principles of Modeling
#### 1. The model influences *how* the problem is attacked.
The model impacts our worldview, and different worldviews lead to different systems.
#### 2. Every model can be expressed at different levels of *precision*.
The best models let you **choose** your degree of detail, depending on:
1. who's viewing it 
   *ex: investors, users, designers*
2. why they need to view it
#### 3. The best models are connected to *reality*.
All models simplify reality, but a good model should reflect the **potentially fatal** characteristics.
#### 4. No *single* model is sufficient.
Every non-trivial system is best approached through a small set of *nearly independently* models. So, Create models that can be built & studied separately but are still interrelated.

![[Visual Modelling Small Set of Models.png|400]]