Mapping shordcodes

| type | sytax | Description |
| --- | --- | --- |
| router | "{router.params.slug}" | Map by routing |
| collection | "{collection.title}" | Map by looped collection key |
| this | "{this.output.0}" | Map by target (clicked element or event) |
| store | "{store.native_click.slug}" | Map by observable store path |
| math | "{math.2+[0]}" | Evaluate math with selected output positions |