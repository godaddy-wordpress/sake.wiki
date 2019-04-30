Follow these steps to use a development version of Saké in a plugin repo. Useful for testing changes to build or deploy processes without cowboy coding in this repo. 🤠 

1. Make sure you have cloned this repo locally
2. `cd` into your sake repo directory, ie `cd ~/code/skyverge/sake`
3. Run `npm link` - this will create a symlink to the sake binary, so you can run `sake` from your CLI
4. Navigate to a plugin repo and use `sake` instead of `npx sake`, for example, `sake config`
5. Tip! You can still use `npx sake` top use the local version installed in the plugin repo