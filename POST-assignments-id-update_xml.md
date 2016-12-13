# POST assignments/:id/update_xml
Updates the xml for an assignment.

## Body Parameters
| Name | Required | Description | Default Value | Example |
| ---- | -------- | ----------- | ------------- | ------- |
| xml | required | The updated xml of an assignment as a string. |  | "<xml xmlns=\"http://www.w3.org/1999/xhtml\"><block type=\"expect\" id=\"v%kq5WgSPvUoxlI1uljg\" x=\"44\" y=\"38\"></block></xml>" |
| points_total | optional | The updated total points of an assignment. |  | 28 |

## Example Request
````javascript
{
  "xml": "<xml xmlns=\"http://www.w3.org/1999/xhtml\"><block type=\"expect\" id=\"v%kq5WgSPvUoxlI1uljg\" x=\"44\" y=\"38\"></block></xml>",
  "points_total": 28
}
````

## Example Response
````javascript
{
  "teacher": {
    "id": "582a1c125789252c48ada271",
    "name": "Severus Snape"
  },
  "id": "583c9865aa877721348f427e",
  "xml": "<xml xmlns=\"http://www.w3.org/1999/xhtml\"><block type=\"expect\" id=\"v%kq5WgSPvUoxlI1uljg\" x=\"44\" y=\"38\"></block></xml>",
  "points_total": 28
}
````
