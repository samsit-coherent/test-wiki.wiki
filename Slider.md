## Configuration
| Property  | Schema | Required | Value(s)   |
| --------- | ------ | -------- | ---------- |
| type      | data   | true     | number \| integer |
| minimum   | data   | true     | `number` |
| maximum   | data   | true     | `number` |
| options.component | ui | true | slider |
| options.step | ui  | false    | `number` |
| options.marks | ui | false    |`Array<number>` |
| options.markOptions | ui | false | [syntax reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat/NumberFormat#parameters) |
| options.markType | ui | false | absolute \| relative |
| options.showInput | ui | false | `boolean` |


## Example
#### Schema
```json
{
  "type": "object",
  "properties": {
    "sample_slider": {
      "type": "integer",
      "minimum": 0,
      "maximum": 100,
    }
  }
}
```
#### UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/sample_slider",
  "options": {
    "component": "slider"
  }
}
```
#### Data
```json
{
  "sample_slider": 0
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
