This page serves to contain up to date information regarding the current file structure of the Source Modules code repository. 

### Current Structure
```
.
├── .github                 # Github related files (Pull request & issue templates and workflows)
├── .husky                  # Husky related files for managing git hooks
├── lib (deprecated)        # Old module bundle files (DEPRECATED)
├── scripts                 # Contains the API documentation generator and module command line app
     ├── docs               # Source API documentation generator files
     ├── templates          # Source Modules system command line application files
├── src                     # Source code for Source modules
     ├── bundles            # Module bundle's files
     ├── tabs               # Module tab's files
     ├── typings            # Types for the Source Modules system global variables (eg. __params)
├── .eslintrc.js            # ESLint code linter settings
├── .gitignore              # Contains files to be ignored by Git version control system
├── .prettierrc.json        # Prettier code formatter settings
├── LICENSE
├── README.md
├── babel.config.js         # Babel transpiler settings
├── modules.json            # Contains metadata regarding Source modules
├── package.json            # Project settings
├── rollup.config.js        # Rollup code bundler settings
├── tsconfig.json           # TypeScript configuration settings
└── yarn.lock               # Data related to project dependencies
```