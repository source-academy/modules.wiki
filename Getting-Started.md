# Setting up the development environment
Follow the following steps to setup your local development environment.

**1. Download and Install NodeJS**\
A stable version of [NodeJS](https://nodejs.org/en/) is required on your local development machine. The latest LTS version is recommended. You can use [nvm](https://github.com/creationix/nvm#installation) _(macOS/Linux)_ or [nvm-windows](https://github.com/coreybutler/nvm-windows#node-version-manager-nvm-for-windows) to switch Node versions between different projects. 

**2. Clone this Repository**\
Clone this repository to your local machine using `git` or your tool of choice.

**3. Install Yarn**\
The modules repository pipelines rely on the [Yarn](https://yarnpkg.com/) package manager. To install the Yarn package manager through [NPM](https://www.npmjs.com/), you can run the following command in the development directory: `npm install yarn`

**4. Install Dependencies**\
Run `yarn install` to install all required node dependencies into the `node_modules` folder.

**5. Install local copy of `frontend`**\
To test modules, a custom version of the frontend is required. Follow the instructions [here](https://github.com/source-academy/frontend) to set this up.

## Development with local versions of `js-slang`

If you require a custom version of `js-slang` follow the instructions [here](https://github.com/source-academy/js-slang#using-your-js-slang-in-your-local-source-academy).

Once your environment has been setup, refer to the following guides to begin creating your own module:
* [Creating a Bundle](../Creating-a-Bundle)
* Creating a Tab (TODO)
