Tropy has recently been extended to support custom functionality via a plugin system.

Users can write plugins, which are essentially JavaScript packages that follow a specified convention.

For a detailed guide on writing a sample plugin, please follow the [Plugin Tutorial](PluginTutorial).

## Hooks

* export

For now, only the export hook is supported, but we are considering adding others (possibly import and UI extensions).

## API

Each plugin contains a `package.json` file, which defines a `hooks` property, that specifies
which Tropy functionality the plugin wants to extend.

```js
{
  "name": "my-plugin",
  "hooks": {
    "export": true
  }
}
```

The package's main file, `index.js` should export a class with the following constructor

```js
class Plugin {
  constructor(config, context) {
  }
}

module.exports = Plugin
```

The `config` parameter receives the plugin's configuration object,
the `context` object various APIs provided by Tropy, notably the logger.

In this case, because we defined the export hook in package.json, the `Plugin.export`
instance method will be called with the jsonld-compressed results of the export.

## Configuration

The user configures the plugins by editing a `config.json` in the `<appData>/plugins` folder.
This file contains an array of _plugin instances_. These are distinguished from plugins, because a 
single plugin could have multiple instances (e.g. the omeka-export plugin could export to a staging
and a production instance).

Each instance is defined by an object that looks like this:

```json
{
  "plugin": "plugin-name",
  "name": "My Plugin",
  "options": {
    "some": "option"
  }
}
```
`plugin` should match the installed package name, `name` is a label the user will see where
appropriate, `options` is an object that will be passed to the plugin's constructor - the later
is specific to the given plugin.

We are considering adding a user interface for editing the config, instead of relying on editing
files directly.

## Context

```js
{
  logger: (args) => {},
  require: (packageName) => {}
}
```
The [logger](https://github.com/tropy/tropy/blob/master/src/common/log.js#L97-L108)
object contains methods like `verbose` or `info`, useful for debugging and writing to Tropy's
log files.

`require` is used like the built-in `require`, it is needed to require packages that Tropy uses
(see [package.json](https://github.com/tropy/tropy/blob/master/package.json#L81-L130)),
e.g. `bluebird` or `jsonld` - so your package does not need to bundle those dependencies.

## Runtime

If the configuration defines a plugin `my-plugin`, Tropy will look for a folder `my-plugin` in it's
`<userData>/plugins` directory. If none is found, it will look in `<userData>/plugins/node_modules`,
for plugins installed via npm.

For development, you can symlink your project to the `plugins` directory.

Tropy will try to reload the plugin source each time the configuration file is modified, without the
need to restart.

## Installation

Open the Preferences window and navigate to the _Plugins_ pane. Click the
_Install Plugin_ button in the footer and navigate to the archive file of the
plugin. Tropy will extract the archive into the `<plugin-name>` directory and a
new entry in the list of plugins will appear. Click the _enable_ button and fill
in the configuration options. After closing the preferences dialog, the plugin
functionality will be activated. If it is an export plugin, an entry will appear
in the export context menu for selected items.

## Dependencies

Plugins can come with their own dependencies, defined in `package.json`.
Dependencies that are not shipped with Tropy, need to be bundled with your
plugin using a module bundler, e.g. _rollup.js_. See the
[tropy-archive](https://github.com/tropy/tropy-archive) plugin for an example of
how to achieve that.
