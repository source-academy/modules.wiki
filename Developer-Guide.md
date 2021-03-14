Below is a brief walkthrough of how to create a sample module called ‘test’, consisting of a ‘test’ bundle and ‘test’ tab.

1. Follow the steps to setup modules [here](https://github.com/source-academy/modules#clone-install-dependencies-and-compile-modules).  

2. Run `yarn module:add` and choose the following options:

```
> Create Module with Side Content Tab 
> What is the name of the bundle? (eg. binary_tree) · test
> Output path: · ./src/bundles/test/index.ts
> What is the name of the tab? (eg. binary_tree) · test
> Output path: · ./src/tabs/test/index.ts
```

3. Edit `src/bundles/test/index.ts`
```typescript
import __Params from '../../typings/__Params';

function test() {
  return “test”;
}

// exported functions
export default function (_params: __Params) {
  return {
    test,
  };
}  
```
4. Edit `src/tabs/test/index.ts`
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
5. Update the `modules.json` file in the root folder to include the new test module
```typescript
{ 
  modules: [
    ...
    {
      name: "test",
      bundle: "test",
      tabs: [
        "test"
      ]
    },
  ]
}
```
6. Follow the steps [here ](https://github.com/source-academy/modules#serving-the-modules-javascript-files)to serve the module files

7. Ensure your cadet frontend is running and has been set up following the instructions [here](https://github.com/source-academy/modules#using-with-cadet-frontend)

8. Navigate to the playground and input the following code into the IDE
```typescript
import { test } from “test”; 
````
9. The test tab should spawn on the top right as shown below:  
![image](https://user-images.githubusercontent.com/50147457/111071723-78f28f80-8512-11eb-9cc6-1ab6a5532b2f.png)

10. Clicking on the test tab renders the jsx written in `src/tabs/test/index.ts`  
![image](https://user-images.githubusercontent.com/50147457/111071735-860f7e80-8512-11eb-855f-6120d06ec142.png)






