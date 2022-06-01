# Usage for Rebage API
The Rebage API Usage wiki records documentation on using the APIs built into the Rebage app.
Sample data is provided for the request as an example of usage along with detailed information
from each endpoint, as well as the response from each endpoint.

## Base URL

API Base URL: https://rebage.uc.r.appspot.com/

## User Authentication

In this section, is how to authenticate a user and how to retrieve the user's
information.

### Regular Authentication

-   [Signup](#signup)

    POST /api/user/signup

Request:

```JSON
{
    "name": string,
    "email": string,
    "password": string
}
```

Response:

```JSON
{
    "success": true,
    "data": {
        "id": integer,
        "name": string,
        "email": string,
        "photo": string | null,
        "token": string
    }
}
```

-   [Signin](#signin)

    POST /api/user/signin

Request:

```JSON
{
    "email": string,
    "password": string
}
```

Response:

```JSON
{
    "success": true,
    "data": {
        "id": integer,
        "name": string,
        "email": string,
        "photo": string | null,
        "token": string
    }
}
```

-   [Google Auth](#google-auth)

    POST /api/user/auth-google

Request:

```JSON
{
    "idToken": string
}
```

Response:

```JSON
{
    "success": true,
    "data": {
        "id": integer,
        "name": string,
        "email": string,
        "photo": string | null,
        "token": string
    }
}
```

-   [Get User Info](#user)

    GET /api/user
    Authorization (Bearer Token):

```JSON
{
    "token": string
}
```

-   [Post Article](#article)

    POST /api/article

Request:

```JSON
{
    "title": string,
    "author": string,
    "source": string,
    "body": string,
    "category": string [reduce | reuse],
    "garbageCategory": string [botolkaca | botolplastik | kaleng | kardus | karet | kertas | plastik | sedotan],
    "photo": string[]
}
```

Response:

```JSON
{
    "success": true,
    "data": {
        "title": string,
        "author": string,
        "source": string,
        "body": string,
        "category": string [reduce | reuse],
        "garbageCategory": string [botolkaca | botolplastik | kaleng | kardus | karet | kertas | plastik | sedotan],
        "photo": string[],
        "createdAt": timestamp,
        "updatedAt": timestamp,
        "id": integer
    }
}
```

-   [Get Articles](#articles)

    GET /api/articles

Response:

```JSON
{
    "success": true,
    "data": [
        {
            "createdAt": timestamp,
            "updatedAt": timestamp,
            "id": integer,
            "title": string,
            "author": string,
            "source": string,
            "body": string,
            "category": string [reduce | reuse],
            "garbageCategory": string [botolkaca | botolplastik | kaleng | kardus | karet | kertas | plastik | sedotan],
            "photo": string[]
        }
    ]
}
```

-   [Get Filtered Article](#filter-articles)

    GET /api/articles?`params`=`value`

The `params` and `value` list:
- ?category=`reduce` | `reuse`

    GET /api/articles?category=reduce

Response:

```JSON
{
    "success": true,
    "data": [
        {
            "createdAt": timestamp,
            "updatedAt": timestamp,
            "id": integer,
            "title": string,
            "author": string,
            "source": string,
            "body": string,
            "category": "reduce",
            "garbageCategory": string [botolkaca | botolplastik | kaleng | kardus | karet | kertas | plastik | sedotan],
            "photo": string[]
        }
    ]
}
```

- ?categoryGarbage=`botolkaca` | `botolplastik` | `kaleng` | `kardus` | `karet` | `kertas` | `plastik` | `sedotan`

    GET /api/articles?categoryGarbage=botolkaca

Response:

```JSON
{
    "success": true,
    "data": [
        {
            "createdAt": timestamp,
            "updatedAt": timestamp,
            "id": integer,
            "title": string,
            "author": string,
            "source": string,
            "body": string,
            "category": string,
            "garbageCategory": "botolkaca",
            "photo": string[]
        }
    ]
}
```

- ?size=`1` | `2` | `...` | `integer`

    GET /api/articles?size=1 (only 1 article response)

Response:

```JSON
{
    "success": true,
    "data": [
        {
            "createdAt": timestamp,
            "updatedAt": timestamp,
            "id": integer,
            "title": string,
            "author": string,
            "source": string,
            "body": string,
            "category": string [reduce | reuse],
            "garbageCategory": string [botolkaca | botolplastik | kaleng | kardus | karet | kertas | plastik | sedotan],
            "photo": string[]
        }
    ]
}
```

- ?page=`1` | `2` | `...` | `integer`

    GET /api/articles?page=1 (only article in page 1 response)

Response:

```JSON
{
    "success": true,
    "data": [
        {
            "createdAt": timestamp,
            "updatedAt": timestamp,
            "id": integer,
            "title": string,
            "author": string,
            "source": string,
            "body": string,
            "category": string [reduce | reuse],
            "garbageCategory": string [botolkaca | botolplastik | kaleng | kardus | karet | kertas | plastik | sedotan],
            "photo": string[]
        }
    ]
}
```

-   [Post Garbage](#garbage)

    POST /api/garbage

Request:

```JSON
{
    "createdAt": timestamp,
    "updatedAt": timestamp,
    "id": integer,
    "name": string,
    "price": integer,
    "image": string
}
```

Response:

```JSON
{
    "success": true,
    "data": {
        "createdAt": timestamp,
        "updatedAt": timestamp,
        "id": integer,
        "name": string,
        "price": integer,
        "image": string
    }
}
```

-   [Get Garbages](#garbages)

    GET /api/garbages

Response:

```JSON
{
    "success": true,
    "data": [
        {
            "createdAt": timestamp,
            "updatedAt": timestamp,
            "id": string,
            "name": string,
            "price": integer,
            "image": string
        },
        ...
    ]
}
```

-   [Detection](#detection)

    POST /api/detection

Request:

```
Key     : image
Value   : your-images.jpg (format can be: .jpeg/jpg | .png | .gif | .bmp | .ico)
```

Response:

```JSON
{
    "success": true,
    "data": {
        "image": string,
        "result": {
            "bounding_boxes": [
                [
                    number,
                    number,
                    number,
                    number
                ]
            ],
            "label_detections": [
                string
            ],
            "scores": [
                number
            ]
        }
    }
}
```

## Contributor

Thanks goes to wonderful people who have contributed to this API:

<table>
  <tr>
  <!-- Person 1 -->
    <td align="center"><a href="https://github.com/bagus2x"><img src="https://avatars.githubusercontent.com/u/54665358?v=4?s=100" width="100px;" alt=""/><br /><sub><b>Tubagus Saifulloh</b></sub></a><br /><a href="https://github.com/bagus2x" title="Cloud">☁️</a><a href="https://github.com/bagus2x" title="Mobile">📱</a></td>
<!-- Person 2 -->
    <td align="center"><a href="https://github.com/bydzen"><img src="https://avatars.githubusercontent.com/u/42274355?v=4?s=100" width="100px;" alt=""/><br /><sub><b>Sultan Kautsar</b></sub></a><br /><a href="https://github.com/bydzen" title="Cloud">☁️</a><a href="https://github.com/bydzen" title="GCP">🌐</a></td>
<!-- Person 3 -->
    <td align="center"><a href="https://github.com/Hanifahmarta"><img src="https://avatars.githubusercontent.com/u/105196353?v=4?s=100" width="100px;" alt=""/><br /><sub><b>Hanifah Marta</b></sub></a><br /><a href="https://github.com/Hanifahmarta" title="Cloud">☁️</a><a href="https://github.com/Hanifahmarta" title="GCP">🌐</a></td>
  </tr>
</table>

**Thats All. Thank you!**