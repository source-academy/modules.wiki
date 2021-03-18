Below is a brief walkthrough of how to create a sample module called ‘test’, consisting of a ‘test’ bundle and ‘test’ tab.

1. Follow the steps to setup modules [here](https://github.com/source-academy/modules#clone-install-dependencies-and-compile-modules).  

2. Run `yarn module:add` and choose the following options:

```
$ What is the name of your new module? (eg. binary_tree)
$ test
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
4. Create `src/tabs/Test/index.tsx`
```typescript
import React from 'react';

type Props = {
  children?: never;
  className?: string;
};

const index: React.FC<Props> = (props) => {
  return <div>Test tab spawned</div>;
};

export default {
  toSpawn: () => true, 
  body: index, 
  label: 'Test Tab',
  iconName: 'build', 
};
```
5. Upate the `modules.json` file in the root folder to include the new test module's tab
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
6. Follow the steps [here ](https://github.com/source-academy/modules#serving-the-modules-javascript-files)to serve the module files

7. Ensure your cadet frontend is running and has been set up following the instructions [here](https://github.com/source-academy/modules#using-with-cadet-frontend)  

An example of the `.env` file for the cadet-frontend to use modules with playground only mode has been provided below:
```
REACT_APP_USE_BACKEND=FALSE
REACT_APP_PLAYGROUND_ONLY=TRUE
REACT_APP_MODULE_BACKEND_URL=http://localhost:8022
```

8. Navigate to the playground and input the following code into the IDE
```typescript
import { test } from “test”; 
````
9. The test tab should spawn on the top right as shown below:  
![image](https://user-images.githubusercontent.com/50147457/111071723-78f28f80-8512-11eb-9cc6-1ab6a5532b2f.png)

10. Clicking on the test tab renders the jsx written in `src/tabs/test/index.ts`  
![image](https://user-images.githubusercontent.com/50147457/111071735-860f7e80-8512-11eb-855f-6120d06ec142.png)






