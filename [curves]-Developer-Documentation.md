![Source Academy Curves Module](https://i.imgur.com/WGNLXae.png?1)

# Introduction
The `curves` module allow user to create, transform and render curves of various shapes and colours onto a `canvas` element. This `canvas` spawns in a dedicated tab when the program is run.

## Documentation
Refer to the module's [documentation](https://source-academy.github.io/modules/documentation/modules/curves.html) for more information on each exposed function's specifications.

## Pre-requisites
- The project requires some basic knowledge about **React**, including the usage of props/state.
- The current API that `curves` uses is **WebGL**. WebGL is a powerful tool for drawing on canvas elements, though limited by its primitive nature. Refer to the [online tutorials](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Tutorial) for more information.
- While going through the tutorial, you may come across a few matrix manipulation and constructor functions, such as `mat4.create()` and `rotate`. All these functions come from package called **glMatrix**, one of the most important dependencies in dealing with WebGL. More info can be found [here](https://glmatrix.net/).
- If there is an interest in doing fancier and cooler things for 3D graphics (e.g. surface rendering, orbit control, lighting, shadow casting etc.), the recommended way forward is to study **ThreeJS**. Since Source Academy is built on react, **React Three Fiber** is also a relevant package to look into.

# Curves in Modules Repository
## Library

## Tabs Component

### Tab Spawning Mechanism
The canvas tab spawns when all the following conditions are fulfilled:
1. `curves` module is imported.
2. The last statement must be a valid render statement (e.g. `draw_connected(100)(t => make_point(t, t));`).
3. The entire program finishes running successfully.

After the canvas tab is spawned, the tab de-spawns if the last statement is not longer a valid render function, but the program still runs successfully.

### User Interface
The user interface consists of the following:
1. A html5 canvas element that displays the rendered curves.
2. A slider that controls the rotation of the rendered curves.
3. A play button that resumes the automated animation of the rotation.

The slider's value ranges from `0` to `2*PI` inclusively. At the first instance when the program is run, 3D rendered curves are set to auto-rotate by themselves. The slider's value also updates according to the current curve's rotation. The animation stops when the user interacts with the slider and manually changes its value. To resume auto-rotation, click the play button. Spam clicking the play button should take no effect.

The slider and the button will be disabled in cases where curves are rendered in 2D.