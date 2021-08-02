## Configuration
| Property  | Schema | Required | Value(s)   |
| --------- | ------ | -------- | ---------- |
| type      | data   | true     | null  |
| options.component | ui | true | inlineFrame |
| options.src | ui   | true     | `valid url` |
| options.height | ui | false   | [syntax reference](https://developer.mozilla.org/en-US/docs/Web/CSS/height#syntax) |
| options.width | ui | false    | [syntax reference](https://developer.mozilla.org/en-US/docs/Web/CSS/width#syntax) |
| options.borderWidth | ui | false | [syntax reference](https://developer.mozilla.org/en-US/docs/Web/CSS/border-width#syntax) |
| options.borderColor | ui | false | [syntax reference](https://developer.mozilla.org/en-US/docs/Web/CSS/border-color#syntax) |
| options.borderStyle | ui | false | [syntax reference](https://developer.mozilla.org/en-US/docs/Web/CSS/border-style#syntax) |

## Example
#### Schema
```json
{
  "type": "object",
  "properties": {
    "sample_inline_frame": {
      "type": "null"
    }
  }
}
```
#### UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/sample_inline_frame",
  "options": {
    "component": "inlineFrame"
  }
}
```
#### Result
![Inline Frame](./assets/inlineframe_default.png)

## Variation: With dashed line
#### UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/sample_inline_frame",
  "options": {
    "component": "inlineFrame",
    "width": "800px",
    "heigth": "400px",
  }
}
```
#### Result
![Inline Frame with different dimension](./assets/inlineframe_dimension.png)

## Variation: Half lengthed
#### UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/sample_horizontal_rule",
  "options": {
    "component": "horizontalRule",
    "borderColor": "blue",
    "borderStyle": "dotted",
    "borderWidth": "5px"
  }
}
```
#### Result
![Inline Frame with different border style](./assets/inlineframe_borderstyle.png)
