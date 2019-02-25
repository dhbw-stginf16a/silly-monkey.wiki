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
{
  "trigger": {
    "type": "GoodMorning"
    "parameters": {
      "name": "Tony",
      "homelocation": {
        "city": "Stuttgart",
        "postalCode": "70174",
        "adress": "Herdweg 29/31"
      },
      "worklocation": {
        "city": "Stuttgart",
        "postalCode": "70178",
        "adress": "Rotebühlpl. 41"
        }
    }
  }
}

{
  "trigger": {
    "type": "PersonalTrainer"
    "parameters": {
      "pollenDensity": "low",
	  "dayTime": "morning",
	  "particulatesDensity": "low"
    }
  }
}
```Programm, mit verschiedenen "libraries"