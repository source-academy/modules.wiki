Below is a brief walkthrough of how to create a sample module called `test`, consisting of a bundle `test` and tab `Test`.

1. Follow the steps to setup modules [here](https://github.com/source-academy/modules#clone-install-dependencies-and-compile-modules).  

2. Run `yarn module` and choose the following options:
```
$ What would you like to create? (module/tab)
> module
$ What is the name of your new module? (eg. binary_tree)
> test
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






