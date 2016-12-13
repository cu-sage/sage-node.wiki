# GET assignments/:id
Returns information for a specified assignment.

## Example Request
````
localhost:8081/assignments/583c9865aa877721348f427e
````

## Example Response
````javascript
{
  "id": "583c9865aa877721348f427e",
  "xml": "<xml xmlns=\"http://www.w3.org/1999/xhtml\"><block type=\"expect\" id=\"v%kq5WgSPvUoxlI1uljg\" x=\"38\" y=\"38\"></block></xml>",
  "teacher": {
    "id": "582a1be95789252c48ada270",
    "name": "Valerie Frizzle"
  },
  "quest_id": "584c3b9f042e59a737c762a7",
  "quest_sort": 2,
  "points_total": 20,
  "points_unlock": 10
}
````
