# Yaw Mensah

I'm interested in the infrastructure layer that other software depends on but rarely sees - systems programming, distributed systems, compilers, runtimes, and performance.

I learn by building from first principles: remove the abstraction, implement what it hides, and understand why the abstraction exists in the first place.

---

## Systems Work

### [Nand2Tetris - Computing Platform from First Principles](https://github.com/hyperactive-panda111/nand2tetris)

Built a complete computing platform from NAND gates upward - boolean logic, ALU, CPU, memory, assembler, VM translator, and Jack compiler, implemented in **HDL** and **C**.

The VM translator implements virtual memory segments, arithmetic and logical operations, and a complete function calling convention in generated Hack assembly. Built the compiler pipeline from tokenization through parsing and code generation, with end-to-end execution verified through Pong.

The implementation uses a **zero-allocation tokenizer** based on pointer-length slices, a **djb2 hash table** for constant-time command lookup, and a typed dispatch pipeline separating parsing from assembly emission.

Currently building the OS module: math routines and a memory allocator running on top of the compiler and VM stack already built.

### [3D Graphics Engine](https://github.com/hyperactive-panda111/3dsoftwarerenderer)

Built a CPU-based 3D rendering pipeline in **C** without graphics APIs - SDL is used only for windowing.

Implemented perspective-correct texture mapping, Z-buffering, six-plane frustum clipping, OBJ loading, camera systems, and the underlying 3D matrix mathematics.

Optimized the rasterization pipeline around **contiguous framebuffer/depth-buffer layouts and sequential memory access**, allowing CPU cache locality and hardware prefetching to work with the renderer's access pattern. Mathematical backface culling eliminates up to **50% of triangles before rasterization**.

<img src="https://raw.githubusercontent.com/hyperactive-panda111/3dsoftwarerenderer/main/assets/renderer-annotated.png" alt="Annotated render showing multi-mesh loading, texture sampling, and wireframe overlay" width="700">

---

## Production Work

### [Canva Clone - Graphic Design SaaS](https://github.com/hyperactive-panda111/canva_clone)

Built a production design platform with real-time canvas editing and subscription billing.

Reduced database write volume by over **70%** by replacing per-frame state persistence with a 1-second atomic debounce pipeline.

Solved a race condition between programmatic undo/redo restoration and history recording using a ref-based mutation guard, preventing history replay from corrupting the active undo stack.

Built the backend API with **Hono** inside **Next.js**, sharing authentication state through middleware and maintaining end-to-end type safety.

### [Nodebase - Workflow Automation Platform](https://github.com/hyperactive-panda111/nodebase)

Built a visual workflow platform for orchestrating durable background jobs across AI providers and third-party services.

The execution engine **topologically sorts user-defined graphs** before execution, guaranteeing dependency-correct ordering regardless of canvas layout. Cross-node context propagation allows downstream nodes to reference upstream execution results through templated configuration.

Integrations follow a common **four-file contract**, allowing new services to be added without modifying shared dispatch logic. Six integrations currently use the architecture.

Execution is durable through **Inngest**, with retryable and non-retryable failures handled separately and live per-node status streamed to the canvas through realtime channels.

---

## Foundations

These shaped how I approach systems problems:

- Bryant & O'Hallaron - *Computer Systems: A Programmer's Perspective*
- Kernighan & Ritchie - *The C Programming Language*
- Petzold - *Code*
- Nisan & Schocken - *The Elements of Computing Systems*
- Zingaro - *Algorithmic Thinking*
- Null & Lobur - *The Essentials of Computer Organization and Architecture*
- Mak - *Writing Compilers and Interpreters*

---

## Currently

Deepening OS and kernel concepts through **OSTEP** while wrapping up memory allocation routines for my custom computing platform.

Open to systems programming, compiler infrastructure, graphics engineering, backend infrastructure, and distributed systems roles.

---

📧 yawamomensah@gmail.com · [LinkedIn](https://www.linkedin.com/in/amo-mensah/)
