## Trigger Router to Use-Case
Structure of parameter object is defined by trigger type
```json
{
  "trigger": {
    "type": "HomeOffice"
    "parameters": {}
  }
}

{
  "trigger": {
    "type": "DailyOverview"
    "parameters": {
       
    }
  }
}

{
  "trigger": {
    "type": "ReiseEmpfehlung"
    "parameters": {
      "destination": "Stuttgart"
    }
  }
}
```Programm, mit verschiedenen "libraries"