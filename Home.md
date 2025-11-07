Do note that this wiki is no longer up to date. The most up to date documentation can be found [here](https://sourceacademy.github.io/modules/devdocs)

# The Source Academy Module System
Welcome to the Source Modules wiki. This wiki serves to contain long-form informative content related to the Source Modules system and its modules. Refer to the sidebar for more information.

Try out Source Academy [here](https://sourceacademy.org). 

The module system imitates ESM Javascript, allowing the use of `import` statements to import external code into Source programs:
```ts
import { draw_connected } from 'curve';
```

Refer to the [development guide](https://github.com/source-academy/modules/wiki/Development-Guide) for information on how to create modules.

## Terminology

These are the 3 main terms the project will be using to refer to the individual components of the Source Modules system. Please follow the set of definitions below to avoid any inconsistencies. 

| **Term**   | **Description**                                                    |
| ---------- | ------------------------------------------------------------------ |
| **Module** | A set of **one** bundle and **zero or more** tabs. |
| **Bundle** | The suite of functions that are provided by the module.            |
| **Tab**    | A user interface used by the module.                               |

## List of Source Modules

For a full list of available source academy modules and their documentation, refer to [this](https://source-academy.github.io/modules/documentation) website.



