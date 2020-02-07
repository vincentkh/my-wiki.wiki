# Table of Contents 

+ [Import](#import)

------------------------------------------------------------------

## Import

| METHOD        | URI                             |
| ------------- | ------------------------------- |
| POST          | /api/import/imports             |

| Header        | Value                           |
| ------------- | ------------------------------- |
| Content-Type  | multipart/form-data             |

| Parameter | Type   | Description                    |
| ----------| ------ | ------------------------------ |
| file      | body   | Excel file                     |
| force     | query  | Boolean flag to force direct upload (default to false if file size > 15kb) |

### Request

```json
file: (binary)
```

### Response

```json
{
  "total": 2,
  "success": 1,
  "errors": 1,
  "{sheet_name}": {
  	"total": 2,
    "errors": 1,
    "success": 1,
    "results": [
    	{
          "action": "POST /api/person/persons",
          "result": {
            "_id": "5e3d0f9998cb7414f166bf6f",
            "registration": "0000000000000",
            "_insertDate": "2020-02-02T02:22:22.222Z",
            "_insertUser": "tester@_test_",
            "_updateDate": "2020-02-02T02:22:22.222Z",
            "_updateUser": "tester@_test_",
            "..."
          }
        },
      {
        "action": "POST /api/core/users",
        "error": {
          "message": "Not Found",
          "name": "Error",
          "stack": "=> ..."
        },
        "payload": {
          "firstName": "John",
          "lastName": "Doe",
          "..."
        }      
      }
    ]
  }
}
```