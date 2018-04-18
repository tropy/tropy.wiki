Your plugin is likely to need some user-defined configuration options.

Although it is possible to have the user edit the config.json file directly,
Tropy plugins can define fields that are editable via the **Plugins** preference
pane. The pane will additionally display the following `package.json` fields:

* name
* version
* description
* repository
* homepage
* label (if not set, the GUI will display the package name)

Their format is described in the [npm package.json
documentation](https://docs.npmjs.com/files/package.json).

Fields for the GUI controls are defined in an `options` array:

```js
"options": [
  {
    "field": "fileName",
    "default": "/path/to/output.csv",
    "hint": "Please specify the location of the output file",
    "label": "Output file"
  }
]
```

#### field
In the above example, your plugin constructor will receive a `config` parameter
with `fileName` set to what the user has specified.

#### type
By default, the 'type' value is 'string' and can be omitted. When set to
'boolean', it will display a checkbox.

#### default
The default value that the GUI controls will present.

#### label
A mandatory text denoting the control element

#### hint
An optional text that is displayed when the cursor hovers over the label

[[PluginGUI.png]]
