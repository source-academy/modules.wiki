This page contains a guide for Source Module authors to create their very own Source Module, complete with a bundle and a tab. The following set of pages assumes knowledge of the contents highlighted in the preceding 3 pages, namely the Development Guide page [here](https://github.com/source-academy/modules/wiki/Development-Guide), the Getting Started page [here](https://github.com/source-academy/modules/wiki/Getting-Started) and the File page [here](https://github.com/source-academy/modules/wiki/File-Structure).

### Introduction

In this guide, we will be creating a Source Module called `drawing`. This example Source Module aims to give Source programs the opportunity to draw onto a HTML Canvas element, using a two dimensional array of pixels. Each pixel is a length 4 array of integers between 0 and 255 inclusive for the red, blue, green and alpha components respectively. 

### Creating the Module

Ensure that your Source Modules code repository has alredy been set up properly. If this is not the case, please refer to the guide [here](https://github.com/source-academy/modules/wiki/Getting-Started) on how to set up a local copy of the Source Modules code repository with the Source Implementations `js-slang` and Source Academy Frontend `cadet-frontend`. 

To create a new module, run the `module` script in your favourite shell's command line interface at the root directory of the Source Modules code repository. Answer the questions that follow accordingly. 
```
yarn run module
> What would you like to create? (module/tab)
module
> What is the name of your new module? (eg. binary_tree)
drawing
```

Your new `drawing` Source module should be added into the `modules.json` manifest file automatically with no tabs. A new folder `drawing` should also be created within the `src/bundles` directory consisting of a single file `index.ts` that is the entry point to your Source Module Bundle's implementation. Below is the updated `modules.json` file.
```
{ ..., "test": { "tabs": [] }, ... }
```
And below is the updated repository structure of the `src` directory
```

```

3. Edit `src/bundles/test/index.ts`
```typescript
import __Params from '../../typings/__Params';

function test() {
  return "test";
}

// exported functions
export default function (_params: __Params) {
  return {
    test,
  };
}  
```

4. Run `yarn module` and choose the following options:
```
$ What would you like to create? (module/tab)
> tab
$ Add a new tab to which module?
> test
$ What is the name of your new tab? (eg. BinaryTree)
> Test
```

5. Edit `src/tabs/Test/index.tsx`
```typescript
import React from 'react';

type Props = {
  children?: never;
  className?: string;
};

type State = {
  counter: number;
};

class Test extends React.Component<Props, State> {
  constructor(props) {
    super(props);
    this.state = {
      counter: 0,
    };
  }

  public render() {
    return <div>This is spawned from the test package</div>;
  }
}

export default {
  toSpawn: (debuggerContext: any) => true, 
  body: (debuggerContext: any) => <Test />, 
  label: 'Test Tab',
  iconName: 'build', 
};
```

6. Check that the `modules.json` file in the root folder includes the new test module and its tab.
```typescript
{ 
  ...
  test: {
    tabs: [
      "Test"
    ]
  },
  ...
}
```

7. Follow the steps [here ](https://github.com/source-academy/modules#serving-the-modules-javascript-files)to serve the module files

8. Ensure your cadet frontend is running and has been set up following the instructions [here](https://github.com/source-academy/modules#using-with-cadet-frontend). An example of the `.env` file for the cadet-frontend to use modules with playground only mode has been provided below:
```
REACT_APP_USE_BACKEND=FALSE
REACT_APP_PLAYGROUND_ONLY=TRUE
REACT_APP_MODULE_BACKEND_URL=http://localhost:8022
```

9. Navigate to the playground and input the following code into the IDE
```typescript
import { test } from “test”; 
````
10. The test tab should spawn on the top right as shown below:  
![image](https://user-images.githubusercontent.com/50147457/111071723-78f28f80-8512-11eb-9cc6-1ab6a5532b2f.png)

11. Clicking on the test tab renders the jsx written in `src/tabs/test/index.ts`  
![image](https://user-images.githubusercontent.com/50147457/111071735-860f7e80-8512-11eb-855f-6120d06ec142.png)






