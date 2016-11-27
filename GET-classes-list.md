# GET classes/list
Returns an array of all classes.

## Example Response
````javascript
[
  {
    "id": "582f81e048de86761a7fb67b",
    "name": "Advanced Potions",
    "teacher": {
      "id": "582a1c125789252c48ada271",
      "name": "Severus Snape"
    },
    "leadership_board": [],
    "students_enrolled": [
      {
        "id": "582f7c1c1489e46faecd12dc",
        "name": "Hermione Granger"
      }
    ]
  },
  {
    "id": "582f7e45d35339723018e6d2",
    "name": "Defense Against Dark Arts",
    "teacher": {
      "id": "582f7e45d35339723018e6d1",
      "name": "Remus Lupin"
    },
    "leadership_board": [],
    "students_enrolled": [
      {
        "id": "582f7c1c1489e46faecd12db",
        "name": "Harry Potter"
      },
      {
        "id": "582f7c1c1489e46faecd12dc",
        "name": "Hermione Granger"
      },
      {
        "id": "582f7c1c1489e46faecd12dd",
        "name": "Ron Weasley"
      }
    ]
  }
]
````