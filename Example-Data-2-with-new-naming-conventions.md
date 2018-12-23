```
    {
      "id": 0,
      "name": "Peas",
      "variety": "",
      "tasks": [
        {
          "type": "Sow Indoors",
          "month": "Feb"
        },
        {
          "type": "Plant Outside",
          "month": "Apr"
        },
        {
          "type": "Harvest",
          "month": "May"
        }
      ]
    }
```

The above is an example of a `TaskSchedule` (formerly a `Note`). More specifically, this is a `PlantSchedule` which is a subclass of `TaskSchedule`. 

An example of a `TaskSchedule` which is NOT a `PlantSchedule` might be something like:

```
    {
      "id": 0,
      "name": "Leaf litter",
      "tasks": [
        {
          "type": "Rake",
          "month": "December"
        },
        {
          "type": "Spread mulch",
          "month": "February"
        },
      ]
    }
```