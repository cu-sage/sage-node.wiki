# POST classes/:id/update_teacher
Updates the teacher instructing a class.

## Body Parameters
| Name | Required | Description | Default Value | Example |
| ---- | -------- | ----------- | ------------- | ------- |
| teacher | required | The identifier of the teacher to be updated. |  | 582f7c1c1489e46faecd12db |

## Example Request
````javascript
{
  "teacher": "582a1c125789252c48ada271"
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
````
