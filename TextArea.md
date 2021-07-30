## Configuration
| Property  | Schema | Required | Value(s)   |
| --------- | ------ | -------- | ---------- |
| type      | data   | true     | string     |
| maxLength | data   | false    | `number`   |
| multi     | ui     | true     | true       |
| allowClear | ui    | false    | `boolean`  |
| rows      | ui     | false    | `number`   |
| showCount | ui     | false    | `boolean`  |
| placeholder | ui   | false    | `string`   |
| autoSize  | ui     | false    | `boolean \| { minRows: number; maxRows: number; }` |

## Example
#### Schema
```json
{
  "type": "object",
  "properties": {
    "sample_textarea": {
      "type": "string"
    }
  }
}
```
#### UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/sample_textarea",
  "options": {
    "multi": true
  }
}
```
#### Data
```json
{
  "sample_textarea": "1234567890"
}
```
#### Result
![TextArea](./assets/textarea_default.png)

## Variation: Specified rows
#### UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/sample_textarea",
  "options": {
    "multi": true,
    "rows": 10
  }
}
```
#### Result
![TextArea Height](./assets/textarea_height.png)

## Variation: Auto Size
#### UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/sample_textarea",
  "options": {
    "multi": true,
    "autoSize": {
      "minRows": 2,
      "maxRows": 6
    }
  }
}
```
#### Result
![TextArea Auto Size](./assets/textarea_autosize.gif)

## Variation: With counter
#### UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/sample_textarea",
  "options": {
    "multi": true,
    "showCount": true
  }
}
```
#### Result
![TextArea Auto Size](./assets/textarea_count.png)

## Variation: With clear button
#### UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/sample_textarea",
  "options": {
    "multi": true,
    "allowClear": true
  }
}
```
#### Result
![TextArea Auto Size](./assets/textarea_clear.png)
