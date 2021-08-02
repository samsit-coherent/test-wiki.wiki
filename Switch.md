## Configuration
| Property  | Schema | Required | Value(s)   |
| --------- | ------ | -------- | ---------- |
| type      | data   | true     | boolean |
| options.component | ui | true | switch |
| options.checkedContent.icon | ui | false | CheckOutlined \| CheckCircleOutlined \| CheckSquareOutlined |
| options.checkedContent.text | ui | false | `string` |
| options.unCheckedContent.icon | ui | false | CloseOutlined \| CloseCircleOutlined \| CloseSquareOutlined |
| options.unCheckedContent.text | ui | false | `string` |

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
  "sample_switch": true
}
```
#### Result
![Switch checked](./assets/switch_default_checked.png)  
![Switch unchecked](./assets/switch_default_unchecked.png)

## Variation: Switch with icon
#### UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/sample_switch",
  "options": {
    "component": "slider",
    "checkedContent": {
      "icon": "CheckOutlined"
    },
    "unCheckedContent": {
      "icon": "CloseOutlined"
    }
  }
}
```
#### Result
![Switch with icon checked](./assets/switch_icon_checked.png)  
![Switch with icon unchecked](./assets/switch_icon_unchecked.png)

## Variation: Switch with text
#### UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/sample_switch",
  "options": {
    "component": "slider",
    "checkedContent": {
      "text": "Yes"
    },
    "unCheckedContent": {
      "text": "No"
    }
  }
}
```
#### Result
![Switch with text checked](./assets/switch_text_checked.png)  
![Switch with text unchecked](./assets/switch_text_unchecked.png)
