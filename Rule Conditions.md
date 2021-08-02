## Without Condition
```json
{
  "rule": {
    "effect": "HIDE",
    "condition": {}
  }
}
```
The effect is enabled when `condition` property is an empty JSON.  
Note: JSON Forms requires a `condition` property with a JSON value inside `rule`. Any other scenarios (without `condition`, `null` value, etc.) will result in error.

## With schema condition
With condition, you need to provide `scope` and `schema`. `scope` is a valid JSON pointer of schema, `schema` is a valid schema for validating data retreived using `scope`.

### Example
#### UI Schema with visibility rule
```json
{
  "type": "Vertical Layout",
  "elements": [
    {
      "type": "Control",
      "scope": "#/properties/name"
    },
    {
      "type": "Control",
      "scope": "#/properties/full_name",
      "rule": {
        "effect": "HIDE",
        "condition": {
          "scope": "#/properties/name",
          "schema": { "enum": ["Pinky", "Jimmy"] }
        }
      }
    }
  ]
}
```
#### Data which `full_name` control won't be displayed
```json
{
  "name": "Pinky"
}
```

## With more conditions
You can chain conditions using `AND` or `OR` operators. You need to define `type` as one of the operators, and put all the conditions as an array under `conditions`.

### `AND` Example
#### UI Schema with visibility rule
```json
{
  "type": "Vertical Layout",
  "elements": [
    {
      "type": "Control",
      "scope": "#/properties/first_name"
    },
    {
      "type": "Control",
      "scope": "#/properties/last_name"
    },
    {
      "type": "Control",
      "scope": "#/properties/full_name",
      "rule": {
        "effect": "HIDE",
        "condition": {
          "type": "AND",
          "conditions": [
            {
              "scope": "#/properties/first_name",
              "schema": { "const": "Pinky" }
            },
            {
              "scope": "#/properties/last_name",
              "schema": { "const": "Lam" }
            }
          ]
        }
      }
    }
  ]
}
```
#### Data which `full_name` control won't be displayed
```json
{
  "first_name": "Pinky",
  "last_name": "Lam"
}
```

### `OR` Example
#### UI Schema with visibility rule
```json
{
  "type": "Vertical Layout",
  "elements": [
    {
      "type": "Control",
      "scope": "#/properties/first_name"
    },
    {
      "type": "Control",
      "scope": "#/properties/last_name"
    },
    {
      "type": "Control",
      "scope": "#/properties/full_name",
      "rule": {
        "effect": "HIDE",
        "condition": {
          "type": "OR",
          "conditions": [
            {
              "scope": "#/properties/first_name",
              "schema": { "enum": ["Pinky", "Jimmy"] }
            },
            {
              "scope": "#/properties/last_name",
              "schema": { "enum": ["Lam", "Leung"] }
            }
          ]
        }
      }
    }
  ]
}
```
#### Data which `full_name` control won't be displayed
```json
{
  "last_name": "Leung"
}
```

### Complex Example
#### UI Schema with visibility rule
```json
{
  "type": "Vertical Layout",
  "elements": [
    {
      "type": "Control",
      "scope": "#/properties/first_name"
    },
    {
      "type": "Control",
      "scope": "#/properties/last_name"
    },
    {
      "type": "Control",
      "scope": "#/properties/full_name",
      "rule": {
        "effect": "HIDE",
        "condition": {
          "type": "OR",
          "conditions": [
            {
              "type": "AND",
              "conditions": [
                {
                  "scope": "#/properties/first_name",
                  "schema": { "const": "Pinky" }
                },
                {
                  "scope": "#/properties/last_name",
                  "schema": { "const": "Lam" }
                }
              ]
            },
            {
              "type": "AND",
              "conditions": [
                {
                  "scope": "#/properties/first_name",
                  "schema": { "const": "Jimmy" }
                },
                {
                  "scope": "#/properties/last_name",
                  "schema": { "const": "Leung" }
                }
              ]
            }
          ]
        }
      }
    }
  ]
}
```
#### Data which `full_name` control won't be displayed
```json
{
  "first_name": "Pinky",
  "last_name": "Lam"
}

{
  "first_name": "Jimmy",
  "last_name": "Leung"
}
```
