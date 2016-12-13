# POST classes/:id/remove_student
Removes a student from a class.

## Body Parameters
| Name | Required | Description | Default Value | Example |
| ---- | -------- | ----------- | ------------- | ------- |
| student | required | The identifier of the student to be removed. |  | 582f7c1c1489e46faecd12db |

## Example Request
````javascript
{
  "student": "582f7c1c1489e46faecd12db"
}
````

## Example Response
````javascript
{
  "id": "582f7c5a2dbc87700d3779de",
  "name": "Potions",
  "teacher": {
    "id": "582a1c125789252c48ada271",
    "name": "Severus Snape"
  },
  "leadership_board": [],
  "students_enrolled": [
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
````
