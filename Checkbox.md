## Configuration
| Property  | Schema | Required | Value      |
| --------- | ------ | -------- | ---------- |
| type      | data   | true     | boolean  |
| component | ui     | true     | checkbox |

## Example
#### Schema
```json
{
  "type": "object",
  "properties": {
    "sample_checkbox": {
      "type": "boolean"
    }
  }
}
```

#### UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/sample_checkbox",
  "options": {
    "component": "checkbox"
  }
}
```

#### Data
```json
{
  "sample_checkbox": true
}
```
Note: When checkbox is unchecked, data will be removed instead of storing `false` as value.

#### Result
![Checkbox](./assets/checkbox.png)
