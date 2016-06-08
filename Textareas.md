Textareas holds a object of objects with textareas to transform into CodeMirror. 

### Example

```js
var editor = new Editor({
    textareas: {
        'editor': {
            'element': '#editor'
        }
    }
});
```

### Documentation

| Options | Type | Default | Description |
|---|---|---|---|
| element | String | | textareas class or id |
| codemirror | Object | {} | textarea specific codemirror options |