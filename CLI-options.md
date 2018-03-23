Sake will automatically parse CLI options and pass them to tasks. However, this does _not_ include plugin-specific CLI options, such as `--bare` for the CoffeeScript plugin. CLI options are designed to be used for lightweight runtime configuration. For example, specifying `--minify=false` will skip minifying scripts and styles during the `compile` task.

Options are passed around as a property of the `sake` object, so any task can look for `sake.options`. The deploy task is using it extensively to pass around prompt answers, etc.

Sake has retained most of the CLI options from our Grunt build system, mostly relating to version bumps and the `upfw` task.

## Global options

* `minify` - whether to minify styles and scripts during compile/build/deploy - defaults to true.

## Task-specific options

### `upfw`

`sake upfw --backwards_compatible=4.4 --minimum_wc_version=2.5.5 --tested_up_to_wc_version=2.7.0 --minimum_wp_version=4.1 --tested_up_to_wp_version=4.6`

* `branch` - the branch to update the plugin framework from, only applicable for framework v4.

### `bump:minreqs`

* `minimum_wc_version` - the minimum required WC version
* `minimum_wp_version` - the minimum required WC version

