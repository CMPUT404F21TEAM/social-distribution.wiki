## General Information

**Service address:** http://127.0.0.1:8000/api/

**Port:** 8000

**Hostname:** http://127.0.0.1

**Prefix:** api/

**Username/Password for Basic Auth:** N/A

## Authors

#### Retrieve all author profiles

`GET http://127.0.0.1:8000/api/authors/`

Sample Response:

```json
{
  "type": "authors",
  "items": [
    {
      "type": "author",
      "id": "http://127.0.0.1:8000/api/author/1",
      "host": "http://127.0.0.1:8000/api/",
      "displayName": "John Doe",
      "url": "http://127.0.0.1:8000/api/author/1",
      "github": "https://github.com/johndoe",
      "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
    },
    {
      "type": "author",
      "id": "http://127.0.0.1:8000/api/author/2",
      "host": "http://127.0.0.1:8000/api/",
      "displayName": "Mary Jane",
      "url": "http://127.0.0.1:8000/api/author/2",
      "github": "",
      "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
    },
    {
      "type": "author",
      "id": "http://127.0.0.1:8000/api/author/3",
      "host": "http://127.0.0.1:8000/api/",
      "displayName": "Adam Smith",
      "url": "http://127.0.0.1:8000/api/author/3",
      "github": "https://github.com/adamsmith",
      "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
    }
  ]
}
```

#### Retrieve the profile of a given author

`GET http://127.0.0.1:8000/api/authors/{author_id}`

Sample Response:

```json
{
  "type": "author",
  "id": "http://127.0.0.1:8000/api/author/1",
  "host": "http://127.0.0.1:8000/api/",
  "displayName": "John Doe",
  "url": "http://127.0.0.1:8000/api/author/1",
  "github": "https://github.com/johndoe",
  "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
}
```