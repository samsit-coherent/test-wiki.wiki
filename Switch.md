## Configuration
| Property  | Schema | Required | Value(s)   |
| --------- | ------ | -------- | ---------- |
| type      | data   | true     | boolean |
| component | ui     | true     | switch |
| checkedContent.icon | ui | false | asdfadsfas |
| checkedContent.text | ui | false | `string` |
| unCheckedContent.icon | ui | false | asdfadsfas |
| unCheckedContent.text | ui | false | `string` |

## Example
#### Schema
```json
{
  "type": "object",
  "properties": {
    "sample_switch": {
      "type": "boolean"
    }
  }
}
```
#### UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/sample_switch",
  "options": {
    "component": "switch"
  }
}
```
#### Data
```json
{
  "sample_slider": true
}
```
#### Result
![Slider](./assets/slider_default.png)

## Variation: With input
#### UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/sample_slider",
  "options": {
    "component": "slider",
    "showInput": true
  }
}
```
#### Result
![Slider with input](./assets/slider_input.png)

## Variation: With step
#### UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/sample_slider",
  "options": {
    "component": "slider",
    "step": 10
  }
}
```
#### Result
![Slider with step](./assets/slider_step.gif)

## Variation: With marks
#### UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/sample_slider",
  "options": {
    "component": "slider",
    "marks": [1, 2, 3, 4, 5]
  }
}
```
#### Result
![Slider with marks](./assets/slider_marks.gif)

## Variation: With mark number formatting
#### UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/sample_slider",
  "options": {
    "component": "slider",
    "marks": [1000, 2000, 3000, 4000, 5000],
    "markOptions": {
      "style": "currency",
      "currency": "JPY"
    }
  }
}
```
#### Result
![Slider with mark options](./assets/slider_markoptions.png)

## Variation: With relative marks
#### UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/sample_slider",
  "options": {
    "component": "slider",
    "marks": [10, 20, 30, 40, 50],
    "markType": "relative"
  }
}
```
#### Result
![Slider with relative marks](./assets/slider_relativemarks.png)
