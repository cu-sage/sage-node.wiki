# POST assignments/new
Creates a new assignment.

## Body Parameters
| Name | Required | Description | Default Value | Example |
| ---- | -------- | ----------- | ------------- | ------- |
| teacher_id    | required | The identifier of the teacher creating the assignment as a string. |  | 582a1c125789252c48ada271 |
| xml           | required | The xml of the assingment as a string. |  | <xml></xml> |
| points_total   | required | The total number of points the assignment is worth. |  | 20 |
| quest         | optional | The identifier of the quest the assignment is in. |  | 5850572b933e66251008dc90 |
| quest_sort     | optional |  |  | 5 |
| points_unlock  | optional | The number of points necessary to unlock the assignment in a quest. |  | 10 |

## Example Request
````javascript
{
  "name": "Defense Against Dark Arts",
  "teacher": "582f7e45d35339723018e6d1"
}
````

## Example Response
````javascript
{
  "id": "585059f3933e66251008dc92",
  "quest_id": "5850572b933e66251008dc90",
  "teacher": {
    "id": "582a1c125789252c48ada271",
    "name": "Severus Snape"
  },
  "xml": "<xml xmlns=\"http://www.w3.org/1999/xhtml\"><block type=\"expect\" id=\"v%kq5WgSPvUoxlI1uljg\" x=\"38\" y=\"38\"></block></xml>",
  "points_total": 26
}
````
