## Configuration
| Property  | Schema | Required | Value(s)   |
| --------- | ------ | -------- | ---------- |
| type      | data   | true     | null  |
| component | ui     | true     | horizontalRule |
| style     | ui     | false    | [syntax reference](https://developer.mozilla.org/en-US/docs/Web/CSS/border-top-style#syntax) |
| width     | ui     | false    | [syntax reference](https://developer.mozilla.org/en-US/docs/Web/CSS/width#syntax) |

## Example
#### Schema
```json
{
  "type": "object",
  "properties": {
    "sample_horizontal_rule": {
      "type": "null"
    }
  }
}
```
#### UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/sample_horizontal_rule",
  "options": {
    "component": "horizontalRule"
  }
}
```
#### Result
![Horizontal Rule](./assets/horizontalrule_default.png)

## Variation: With dashed line
#### UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/sample_horizontal_rule",
  "options": {
    "component": "horizontalRule",
    "style": "dashed"
  }
}
```
#### Result
![Horizontal Rule](./assets/horizontalrule_dashed.png)

## Variation: Half lengthed
#### UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/sample_horizontal_rule",
  "options": {
    "component": "horizontalRule",
    "width": "50%"
  }
}
```
#### Result
![Horizontal Rule](./assets/horizontalrule_half.png)
