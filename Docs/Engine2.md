# Engine-2 (Compiler)

This file will discuss the overall architecture of the backend layer of the Editor, which is the layer that understands the user's design through the canvas and outputs the JS code using our Framework.
___
## Overview
The components provided from the canvas are components already present in the Framework, which just need to be properly placed in their positions without using any advanced AI/ML system.
It will be a classical compiler-type design that understands the data and outputs the frontend to the user.
___
## Planning
The editor's initial code will be written for Engine-2; as a result, we will use deterministic test/fake inputs that we assume will match the output from the canvas down the line, and build the proper compiler on top of them. The goal is not to hardcode the compiler to memorize the test data, but to write a general compiler and test it against the expected output—just like a machine learning process, except we will not use any ML/AI algorithms; it is purely compiler-based, so it will be easy to run across devices.
___
## Expected Inputs
The output from the canvas will be a single Anti-DOM JSON file containing both the tree-like structure and each component's positional data (`bounds`). The compiler should use both to cross-verify the positioning of the components and properly place them at their positions.
___
## Final Output
The final output will be Framework-oriented code, just like transpiling (like TypeScript → readable JS or Sass → CSS), that users can easily understand and use through API calls. The final raw code should not be gibberish or compiled/hashed JS code; it should be simple, human-like written code following the Framework's architecture.
___
## Anti-DOM
Anti-DOM (or Reverse DOM) is the tree structure from the canvas that uses the tree-like visual/descriptive information of each component to output functioning code. Unlike a DOM, which converts code into a design, we do it in reverse order—not that we hate the DOM or don't use it at all; that is not the case.
___
## Five Layer Pipeline
This describes how the Anti-DOM JSON data from the canvas is converted into the final code.
- ### Positioning Mapper
  Layer 1 of Engine-2. It takes the Anti-DOM JSON from the Canvas Tracker and reads each component's object `bounds` (`x, y, w, h`) without using any CV. It normalizes parent-relative coordinates, verifies containment, checks overlaps/z-order, and groups aligned edges so the next layers can work with clean positions.
- ### Component Understander
  Takes the mapped nodes from Layer 1 and identifies which Framework equivalent each component maps to (using the shared component list). It also keeps reusable custom components intact as single units instead of breaking them apart.
- ### Position Maker
  Uses the Positioning Mapper's data and the recognized components to group siblings into layout containers (`Row`, `Column`, `Grid`, `Stack`) with inferred `gap` and `padding`. The resulting layout is cross-verified afterward against the original `bounds`.
- ### Proportions Engine
  After layout positions are set, this layer converts fixed pixel `bounds` into responsive sizing rules (`fill`, `hug`, `fixed`, `flex`, `aspectRatio`) so the page adapts when the window resizes, while respecting any explicit user overrides.
- ### JS Emitter
  The final layer of the pipeline. It takes the data from all previous layers and emits clean, readable JS code using our Framework, including imports, attributes/events, and `id` references.
___
## Tech Stack
- **Language:** JavaScript (Node.js, ES Modules) — matches `../Framework/`.
- **Validation:** `Ajv` — checks the Anti-DOM JSON before compiling.
- **Layout Check:** `yoga-layout` (Flexbox) and **Playwright** (real browser check).
- **Code Output:** Structured templates (`astring` or Babel if needed) + **Biome** to format.
- **Testing & Dev:** **Vitest** and **Vite**.
___
## Extra Information
- **Available Components:** A single common file will be provided for both engines listing the available components that can be used.
- **API Docs:** `../Framework/Docs` contains all the necessary documents for each component.