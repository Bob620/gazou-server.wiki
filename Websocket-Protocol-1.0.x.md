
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
| artist | String |  |
| tags | String Array |  |

```json
{
    "event": "upload",
    "data": {
        "hash": "",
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

## Search
search.dateModified

search.dateAdded

search.artist

search.tags

#### Not Yet Implemented
search.randomByArtist

search.randomByTags

## Authenticate
authenticate.init

authenticate.submit

## Get
 get.single
```json
{

}
```

get.batch

#### Not Yet Implemented
get.singleRandom

get.batchRandom
