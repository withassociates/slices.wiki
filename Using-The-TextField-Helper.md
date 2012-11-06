To use the textfield helper in a slice, add it to the template (e.g. `app/slices/example/templates/examples.hbs`) as follows:

```hbs
{{textfield field="example"}}
```

To customise the toolbar:

```hbs
{{#textfield field="example"}}
  <a data-wysihtml5-command="underline">Underline</a>
{{/textfield}}
```

To include default tools with custom ones:

```hbs
{{#textfield field="example" includeDefaultTools="true"}}
  <a data-wysihtml5-command="underline">Underline</a>
{{/textfield}}
```

For a full list of supported commands, see:
https://github.com/xing/wysihtml5/wiki/Supported-Commands