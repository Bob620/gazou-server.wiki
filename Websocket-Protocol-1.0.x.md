
# Websocket Protocol 1.0.x
All json is formatted with this structure. The data field can have any type inside it, as defined by the specific call
```json
{
    "event": "",
    "data": *,
    "callback": ""
}
```
## Errors (Server -> Client)
```json
{
    "event": "error",
    "data": {
        "event": "",
        "message": ""
    },
    "callback": ""
}
```


## update
#### (Client -> Server)
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
| uuid | String | Required |
| metadata | Object | Required |
| artist | String |  |
| addTags | String Array |  |
| removeTags | String Array |  |
```json
{
    "event": "update",
    "data": {
        "uuid": "",
        "metadata": {
            "artist": "",
            "addTags": [""],
            "removeTags": [""]
        }
    },
    "callback": ""
}
```
#### Server Response on Success
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
| [uuid] | Object | Literally the uuid updated |
```json
{
    "event": "update",
    "data": {
            [uuid]: [updated metadata]
        }
    },
    "callback": ""
}
```

## remove.single
#### (Client -> Server)
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
| uuid | String | Required |
```json
{
    "event": "remove.single",
    "data": {
        "uuid": ""
        }
    },
    "callback": ""
}
```
#### Server Response on Success
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
|  | String Array | Deleted uuid |
```json
{
    "event": "update",
    "data": [uuid],
    "callback": ""
}
```
## remove.batch
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
| uuids | String Array | Required |
#### (Client -> Server)
```json
{
    "event": "remove.batch",
    "data": {
        "uuids": [""]
    },
    "callback": ""
}
```
#### Server Response on (partial) Success
##### May not delete all requested images, returned array have been deleted.
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
|  | Array | Deleted uuids |
```json
{
    "event": "update",
    "data": [uuids]
    },
    "callback": ""
}
```

## upload
#### (Client -> Server)
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
| hash | String | Required |
| hash | String  | Required, jpg, png, jpeg, or gif |
| artist | String |  |
| tags | String Array |  |

```json
{
    "event": "upload",
    "data": {
        "hash": "",
        "type": "",
        "artist": "",
        "tags": [""]
    },
    "callback": ""
}
```
#### Server Response on Success
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
| uuid | String |  |
| uploadLink | String | [Webserver](https://github.com/Bob620/gazou-server/wiki/Webserver-1.0.x) |
```json
{
    "event": "upload",
    "data": {
        "uuid": "",
        "uploadLink": ""
    },
    "callback": ""
}
```

## search.dateModified
#### (Client -> Server)
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
| min | Number | Required, unix timestamp |
| max | Number | Required, unix timestamp |
| count | Number | default 10 |
| startPosition | Number | default 0 |

```json
{
    "event": "search.dateModified",
    "data": {
        "min": 1539070438,
        "max": 1539070438,
        "count": 10,
        "startPosition": 0
    },
    "callback": ""
}
```
#### Server Response on Success
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
|  | String Array | Valid uuids |
```json
{
    "event": "search.dateModified",
    "data": [uuids],
    "callback": ""
}
```
## search.dateAdded
#### (Client -> Server)
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
| min | Number | Required, unix timestamp |
| max | Number | Required, unix timestamp |
| count | Number | default 10 |
| startPosition | Number | default 0 |

```json
{
    "event": "search.dateAdded",
    "data": {
        "min": 1539070438,
        "max": 1539070438,
        "count": 10,
        "startPosition": 0
    },
    "callback": ""
}
```
#### Server Response on Success
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
|  | String Array | Valid uuids |
```json
{
    "event": "search.dateAdded",
    "data": [uuids],
    "callback": ""
}
```
## search.artist
#### (Client -> Server)
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
| name | String | Required |
| count | Number | default 10 |
| startPosition | Number | default 0 |

```json
{
    "event": "search.artist",
    "data": {
        "name": "",
        "count": 10,
        "startPosition": 0
    },
    "callback": ""
}
```
#### Server Response on Success
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
|  | String Array | Valid uuids |
```json
{
    "event": "search.artist",
    "data": [uuids],
    "callback": ""
}
```
## search.tags
#### (Client -> Server)
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
| tags | String Array | Required |
| count | Number | default 10 |
| startPosition | Number | default 0 |

```json
{
    "event": "search.tags",
    "data": {
        "tags": [""],
        "count": 10,
        "startPosition": 0
    },
    "callback": ""
}
```
#### Server Response on Success
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
|  | String Array | Valid uuids with ALL tags |
```json
{
    "event": "search.tags",
    "data": [uuids],
    "callback": ""
}
```

## search.randomByArtist
#### (Client -> Server)
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
| artist | String | Required |
| count | Number | default 1 |
| startPosition | Number | default 0 |

```json
{
    "event": "search.randomByArtist",
    "data": {
        "tags": [""],
        "count": 1,
        "startPosition": 0
    },
    "callback": ""
}
```
#### Server Response on Success
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
|  | String Array | Valid random uuids with artist |
```json
{
    "event": "search.randomByArtist",
    "data": [uuid],
    "callback": ""
}
```
## search.randomByTags
#### (Client -> Server)
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
| tags | String Array | Required |
| count | Number | default 10 |
| startPosition | Number | default 0 |
##### Currently supports up to 1 tag.

```json
{
    "event": "search.randomByTags",
    "data": {
        "tags": [""],
        "count": 1,
        "startPosition": 0
    },
    "callback": ""
}
```
#### Server Response on Success
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
|  | String Array | Valid random uuids with ALL tags |
```json
{
    "event": "search.randomByTags",
    "data": [uuids],
    "callback": ""
}
```

## authenticate.init
#### (Client -> Server)
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
|  | String | Required, User Id |
```json
{
    "event": "authenticate.init",
    "data": {
        "id": "1234"
    },
    "callback": ""
}
```
#### Server Response on Success
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
| beginAuth | Boolean | Always true, else sends an error |
```json
{
    "event": "authenticate.init",
    "data": {
        "beginAuth": true
    },
    "callback": ""
}
```
## authenticate.submit
#### (Client -> Server)
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
|  | String | Required, sent via [Discord Bot](https://github.com/Bob620/gazou-server/wiki/Discord-Bot-1.0.x) |

```json
{
    "event": "authenticate.submit",
    "data": {
        "token": "8sEe4n"
    },
    "callback": ""
}
```
#### Server Response on Success
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
|  | Boolean | Always true, else sends and error |
```json
{
    "event": "authenticate.submit",
    "data": {
        "authed": true
    },
    "callback": ""
}
```
## get.single
#### (Client -> Server)
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
| uuid | String | Required |

```json
{
    "event": "get.single",
    "data": {
        "uuid": ""
    },
    "callback": ""
}
```
#### Server Response on Success
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
| [uuid] | Object | Literally the uuid |
```json
{
    "event": "get.single",
    "data": {
        [uuid]: [metadata]
    },
    "callback": ""
}
```
## get.batch
#### (Client -> Server)
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
| uuids | String Array | Required |

```json
{
    "event": "get.batch",
    "data": {
        "uuids": [""]
    },
    "callback": ""
}
```
#### Server Response on Success
##### May not return all uuid's metadata, such as if they don't exist
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
| [uuid] | Object | Literally the uuid, can have as many as requested |
```json
{
    "event": "get.batch",
    "data": {
        [uuid]: {metadata}
    },
    "callback": ""
}
```

## get.random
#### (Client -> Server)
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
| count | Number | Default 1 |

```json
{
    "event": "get.random",
    "data": {
        "count": 1
    },
    "callback": ""
}
```
#### Server Response on Success
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
|  | String Array | random uuids, attempts to return as many as requested |
```json
{
    "event": "get.batch",
    "data": [uuids],
    "callback": ""
}
```

## get.artist
#### (Client -> Server)
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
|  | String | Artist's name |

```json
{
    "event": "get.artist",
    "data": "artistName",
    "callback": ""
}
```
#### Server Response on Success
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
| links | Object | link location mapped to a link name |
| description | String | Description if any |
```json
{
    "event": "get.artist",
    "data": {
        "links": {
            "pixiv": "pixiv.com"
        },
        "description": ""
    },
    "callback": ""
}
```

## has.singleHash
#### (Client -> Server)
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
| hash | String | Required |

```json
{
    "event": "has.singleHash",
    "data": {
        "hash": ""
    },
    "callback": ""
}
```
#### Server Response on Success
##### Will return the hash if it exists
| `data` | Type | Notes |
|:--:|:--:|:--:|
|  | String Array | Literally the hash |
```json
{
    "event": "has.singleHash",
    "data": [
        hash
    ],
    "callback": ""
}
```

## has.batchHash
#### (Client -> Server)
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
| hashes |  |  |

```json
{
    "event": "has.batchHash",
    "data": {
        "hashes": [""]
    },
    "callback": ""
}
```
#### Server Response on Success
##### Will return the hashes that exist
| `data` | Type | Notes |
|:--:|:--:|:--:|
|  | String Array | Literally the hash, can have as many as requested |
```json
{
    "event": "has.batchHash",
    "data": [
        hash
    ],
    "callback": ""
}
```

## setArtist
#### (Client -> Server)
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
| artistName | String | Required |
| metadata | Object | Required |

```json
{
    "event": "setArtist",
    "data": {
        "artistName": "test"
        "metadata": {
            "description": "",
            "addLinks": {
                "pixiv": "http://pixiv.com"
                "youtube": "http://youtube.com"
            },
            "removeLinks": [
                "brokenLinkA"
            ]
        }
    },
    "callback": ""
}
```
#### Server Response on Success
##### Will return the hashes that exist
| `data` Key | Type | Notes |
|:--:|:--:|:--:|
| links | Object | link location mapped to a link name |
| description | String | Description if any |
```json
{
    "event": "setArtist",
    "data": {
        "links": {
            "pixiv": "pixiv.com"
        },
        "description": ""
    },
    "callback": ""
}
```
