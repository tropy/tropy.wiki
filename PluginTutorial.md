This tutorial will help you learn how to write a simple CSV export plugin.

Our plugin will export only an item's title, as well as the location of its
first photo. It is not meant to be comprehensive, but only an illustration for
writing Tropy plugins.

No knowledge of the command line is required to write a Tropy plugin, though
some basics are recommended.

Please refer to the [Plugin system](PluginSystem) page, if you need details on
how it works.

## Setup

To begin, create a folder, for the purpose of this tutorial, in your home
directory.

    mkdir ~/csv-export
    cd !$

Create a `package.json` with the following content. Alternatively, use `npm
init` and answer the prompts to create the same.

```js
{
  "name": "csv-export",
  "main": "index.js",
  "hooks": {
    "export": true
  }
}
```

Create an `index.js` file, with the following content.

```js
class Plugin {
  constructor(config, context) {
    this.config = config
    this.context = context
  }

  async export(data) {
    // empty for now
  }
}

module.exports = Plugin
```

If you have installed Node, running the file with `node .` should return without
errors.

## Connecting to Tropy

Through the Tropy menu, go to the _Help -> Show Plugins Folder_, and note the location.
You can either place your `csv-export` folder there, or symlink it:

    cd ~/Library/Application\ Support/Tropy/plugins
    ln -s ~/csv-export 

Open the `config.json` file in the plugins folder. If this is your first plugin,
it will contain an empty array: `[]`. Add the following between the square
brackets:

```js
{
  "plugin": "csv-export",
  "name": "Export to CSV",
  "options": {
    "output": "/path/to/items.csv"
  }
}
```

If the `csv-export` folder and `config.json` file are both in your plugins
folder, Tropy should pick up the change - you will notice, that the context menu
has been populated with an _Export to CSV_ entry.

## Export function

Since the plugin does not yet do anything, let's add some functionality next. Open
`csv-export/index.js` and change the contents of the _export_ function to the
following:

```js
const { logger } = this.context
logger.info('Exporting items to CSV...')

const writeStream = require('fs').createWriteStream(this.config.output)

for (let items of data) {
  for (let item of items['@graph']) {
    try {
      writeStream.write(`"${item.title}","${item.photo[0].path}"\n`)
    } catch (e) {
      logger.error(e.message)
    }
  }
}

writeStream.end()
```

After any changes to the plugin code, Tropy needs to be restarted
for the changes to take effect.

The complete code for the `index.js` file can be found
[here](https://gist.github.com/styts/01055fd5fb1b36a52547e30cab31a28d).

## Debugging

Tick _Tropy -> Preferences -> Global -> Enable Developer Mode_ checkbox to
enable the _Developer_ menu.

A new menu entry _Developer -> Toggle Developer Tools_ will show the Chrome
DevTools.

You can now include `debugger` somewhere in your code, and execution will pause,
allowing you to inspect the scope.

Alternatively, your plugin constructor receives a context - if you save it to
_this_, you can later use `this.context.logger('message')` to write to the
_project.log_ file in the Tropy logs folder.

## Distributing

When you are ready to share the plugin with other users, simply compress its
files into a zip archive named `csv-export.zip`. Users can then install this
files though the Tropy menu at _Help -> Install Plugin..._.