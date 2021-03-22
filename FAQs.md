# Frequently Asked Questions

* [Set Up and Configuration](https://github.com/source-academy/modules/wiki/FAQs#set-up-and-configuration)
  * [How do we use our own local version of the js-slang interpreter with the modules?](https://github.com/source-academy/modules/wiki/FAQs#how-do-we-use-our-own-local-version-of-the-js-slang-interpreter-with-the-modules)
  * [Is it possible to be using modules served from more than one location simultaneously?](https://github.com/source-academy/modules/wiki/FAQs#is-it-possible-to-be-using-modules-served-from-more-than-one-location-simultaneously)
* [Language Specifications](https://github.com/source-academy/modules/wiki/FAQs#language-specifications)
  * [Can a user on Source Academy import more than one module at once?](https://github.com/source-academy/modules/wiki/FAQs#can-a-user-on-source-academy-import-more-than-one-module-at-once)
* [Tabs](https://github.com/source-academy/modules/wiki/FAQs#tabs)
  * [Why is my Tab not spawning on Source Academy?](https://github.com/source-academy/modules/wiki/FAQs#why-is-my-tab-not-spawning-on-source-academy)
* [Interaction with `js-slang`](https://github.com/source-academy/modules/wiki/FAQs#interaction-with-js-slang)
  * [How can we switch to the Source interpreter rather than the Source transpiler?](https://github.com/source-academy/modules/wiki/FAQs#how-can-we-switch-to-the-source-interpreter-rather-than-the-source-transpiler)

---

## Set Up and Configuration

### How do we use our own local version of the js-slang interpreter with the modules?
> I have made some code changes to js-slang library and I want to test them out with my own local modules. 

To use your local `js-slang` interpreter with your local modules, you will need to follow the steps below. 
1. Serve your modules on a local server, done by transpiling your modules into JavaScript (`yarn build`) and then serving them as static assets (`yarn serve`). The default url for the local server is `http://localhost:8022`. Note that `yarn serve` serves the contents of the `build` folder. 
2. Ensure that your local version of `js-slang` is linked to your local `cadet-frontend`. This is achieved by `yarn link` at the local `js-slang` root folder and `yarn link js-slang` at the local `cadet-frontend` root folder.
3. Ensure that your `cadet-frontend` environment variable `REACT_APP_MODULE_BACKEND_URL` is set to the address of your locally served modules server (from step 1). Again, the default url for the local server is `http://localhost:8022`.
4. Start your `cadet-frontend` web server locally to test your module.

### Is it possible to be using modules served from more than one location simultaneously?
> I want to use my own modules served from `http://localhost:8022` and the official modules from `https://source-academy.github.io/modules` at the same time. Is it going to be possible?

It is not possible to be retrieving the modules' JavaScript files from more than one place simultaneously. The endpoint to retrieve the modules' JavaScript files from is the one in `cadet-frontend` evironment variable `REACT_APP_MODULE_BACKEND_URL` in the `.env` file. If you are using the `js-slang` library without `cadet-frontend`, the default source will be `https://source-academy.github.io/modules`.

## Language Specifications

### Can a user on Source Academy import more than one module at once?
> Am I able to run the following code in Source?
```source
import { function_a } from "module_a";
import { function_b } from "module_b";

function_a();
function_b();
```

Yes this is possible.

## Tabs

### Why is my Tab not spawning on Source Academy?
> Why is my tab not spawning on Source Academy? It is importing the functions but not spawning the tab.

* Check that the `toSpawn()` function in the Tab's `index.ts` returns `true` in your context.
* Check that the environment variable `REACT_APP_MODULE_BACKEND_URL` of the running `cadet-frontend` web server is set to the correct url.
* Check that `modules.json` in the root folder of the modules repository contains your module and your tab and that it is spelled correctly (eg. `{ module: { tabs: [ "Tab" ] } }`).
* Refresh your browser with empty cache and hard reload. 
* Build and restart your modules static server again with `yarn build` and `yarn serve`.

## Interaction with `js-slang`

### How can we switch to the Source interpreter rather than the Source transpiler?
> I am modifying `js-slang`'s Source interpreter and need to change the mode of evaluation from the Source transpiler (default) to the Source interpreter. 

Include `"enable verbose";` as the first line of your program. Other functions of this setting can be found [here](https://github.com/source-academy/js-slang/blob/master/README.md#error-messages).

Note that the Source Academy frontend also switches to the interpreter as soon as a breakpoint is set. An example of a system that requires that the interpreter is run instead of the transpiler is the environment model visualizer.
