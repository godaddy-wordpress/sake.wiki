## Steps

Follow these steps to use a development version of Saké in a plugin repo. Useful for testing changes to build or deploy processes without cowboy coding in this repo. 🤠

1. Make sure you have cloned this repo locally
2. `cd` into your sake repo directory, ie `cd ~/code/godaddy-wordpress/sake`
3. Run `npm install`
4. Run `npm link` (_**not**_ `npm link sake`) — this will create a symlink to the sake binary, so you can run `sake` from your CLI
5. Navigate to a plugin repo and use `sake` instead of `npx sake`, for example: `sake config`
6. Tip! You can still use `npx sake` to use the local version installed in the plugin repo

## Troubleshooting

### `sake` throws errors / wrong version is running

In the eventuality that running `sake` throws errors, you should verify that the right version of `sake` is being used. This may happen if you have used `npm link` with `sudo` in some Linux installations.
Try `which sake` (or `sudo which sake`) to see which copies of `sake` you have. To confirm the command resolves to your local checkout, follow it all the way through:
```bash
readlink -f "$(which sake)"
# → …/sake/bin/sake.js inside your cloned repo
```
A workaround could be to run `sake` with its full path, e.g. `/usr/bin/sake` (depending on `which` output), to see if issues are resolved — although you could symlink that version to avoid typing the full path each time.