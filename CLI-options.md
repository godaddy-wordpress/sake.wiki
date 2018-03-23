Sake will automatically parse CLI options and pass them to tasks. However, this does _not_ include plugin-specific CLI options, such as `--bare` for the CoffeeScript plugin. CLI options are designed to be used for lightweight runtime configuration. For example, specifying `--minify=false` will skip minifying scripts and styles during the `compile` task.

Options are passed around as a property of the `sake` object, so any task can look for `sake.options`. The deploy task is using it extensively to pass around prompt answers, etc.

Sake has retained most of the CLI options from our Grunt build system, mostly relating to version bumps and the `upfw` task.