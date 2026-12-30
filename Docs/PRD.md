# Project Vision
With the existing framework `../Framework/`, which solves the issue of heavy boilerplate code and gives the user premade custom components they can use in their projects with simple JS code, this project will be a step better: it will use the existing framework to develop a complete Visual-to-Code Editor and Compiler so that users can easily create unique websites from simple Figma-like designs.
___
# Engine 1 (The Editor)

The Editor is the frontend that the user will interact with. We will use a simple Adobe Illustrator-like tool and provide the user with the shapes we have already made in the framework and that are available to use. The users can interact with the shapes, perform changes, place them however they want, and create different designs with them.
___
# Canvas Tracker (Middle Layer)

This is the main layer that acts as the middle translating layer from the user's designs on the screen to the next Engine. This layer's main goal is to properly identify the user's designs and the positioning of their shapes, create a tree-like structure like an Anti-DOM, and create a respective JSON file for verification of the tree and data.
___
# Engine 2 (Compiler)

This is the main code writer of the project. This Engine will use the data from the Canvas Tracker and build the actual final compiled JS code for the frontend. The compiler layer will also provide the API in code so that the user can access these components directly in their code if they only want to use these shapes.
___
## Extra Information
- **Non-Goal:** No use of computer vision or runtime AI.
- **Build Order:** Engine 2 + Middle Layer data, and then Engine 1.
- **API:** Currently the API is `../Framework/`; later on, the API could change depending on the launch.
- **API Docs:** `../Framework/Docs` contains all the necessary documents for each component.
- **Two-File Output Contract:** `Page.ui.js` is compiler-owned (safe to regenerate), while `Page.logic.js` is developer-owned (never touched by the compiler; accesses elements via `ui.get(id)` and controls state changes for `createDynamic` areas).