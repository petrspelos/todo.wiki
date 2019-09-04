## Welcome to the todo wiki!

### Routes

What follows is a list of requests the webAPI supports.

**[GET] {server}/api/about**

👤 No authentication required.

_Returns the application type. This can be used as a handshake request to ensure the API responds. Usual response is: `Personal_ToDo_Application`_

---

**[GET] {server}/api/todo/list**

🔒 Authentication is required.

_Returns a list of ToDo items in a JSON form. Here is a sample response:_

```json
[
    {
        "id": "e2a34bad-d874-4879-a2e9-8e69cbd00254",
        "description": "Buy Milk."
    },
    {
        "id": "29320a25-7325-4663-aa34-25d5a07bd041",
        "description": "Buy Bread"
    }
]
```

---

**[POST] {server}/api/todo/add**

🔒 Authentication is required.

_Adds a new todo item. This endpoint expects a UTF-8 encoded JSON structure passed with the POST request. Example JSON:_

```json
{
    "Description": "New item to add."
}
```

---

**[DELETE] {server}/api/todo/remove**

🔒 Authentication is required.

_Removes a ToDo item based on it's GUID. (IDs can be found through the "list" endpoint). This endpoint expects a UTF-8 encoded JSON structure passed with the DELETE request. Example JSON:_

```json
"92eea22f-ad2a-456f-afc9-b68d81edd285"
```