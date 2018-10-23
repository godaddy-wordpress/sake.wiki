Follow these steps to use a local version of Saké in a plugin repo. Useful for testing changes to build or deploy processes without cowboy coding in this repo. 🤠 

1. Run `$ npm uninstall skyverge/sake` in your project to remove the current Saké implementation.
1. Configure a dev dependency in the project's `package.json` for Saké  instead of pulling from GitHub.

   Replace

   ```json
   "devDependencies": {
     "sake": "github:skyverge/sake"
   },
   ```

   with 

   ```json
   "devDependencies": {
     "sake": "file:../../skyverge-code/sake"
   },
   ```

   where you use the file path for your local Saké project, relative to the current project.

1. Remove your local `node_modules` directory from the project.

1. run `$ npm install` to install packages from `package.json` using your local Saké  project now.

   You can check your config by `cd`ing into a plugin directory and running `$ npx sake config` to be sure your local sake instance is working as expected.

You can reverse the process by using `npm uninstall` again, deleting your `node_modules` directory, and reverting your changes to the `package.json` file.