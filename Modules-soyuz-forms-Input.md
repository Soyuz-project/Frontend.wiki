# form/Input

| Properties | Default | Description |
| --- | --- | --- |
| className | String | CSS classes list. |
| source_map | Object |  Link field to active data structure.|

# source_map examples

Set value to indexed collection data (setup from event)
```
"source_map": {
  "collection": "name"
}
```
-----

Set value to observable store by path (setup from native_click)
```
"source_map": {
  "click": "content"
}
```
-----

Set value to observable store by path (setup directly)
```
"source_map": {
  "source_path": "pages.0.blocks.2.attrs.content"
}
```

