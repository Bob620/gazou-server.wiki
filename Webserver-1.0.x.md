## Success Codes (Server -> Client)
200 - The request was successful and is returning data

201 - The request was successful and a new resource was created

## Error Codes (Server -> Client)
500 - Something went wrong internally

400 - Invalid data was sent to the server to a valid URL

404 - URL not found

410 - Upload URL isn't valid and should never be valid again (assuming you got it from the ws server)

## upload
#### (Client -> Server)
**POST** */upload/[uuid]*
This URL should be provided by the socket when a successful [metadata upload](https://github.com/Bob620/gazou-server/wiki/Websocket-Protocol-1.0.x#upload) returns to the client

**enctype:** multipart/form-data
**Content-Type:** image/jpeg ***or*** image/png ***or*** image/gif

| Key | Value | Notes |
|:--:|:--:|:--:|
| image | * | Required |

#### Server Response on Success
Returns status 201
```json
{
    "link": ""
}
```

## get/single
#### (Client -> Server)
**GET** */get/single/[uuid]*

#### Server Response on Success
Returns status 200 with metadata structured like the [Websocket single](https://github.com/Bob620/gazou-server/wiki/Websocket-Protocol-1.0.x#getsingle)

Returns status 200 with `{}` if item not found

## get/batch
#### (Client -> Server)
**GET** */get/batch*

Will return each uuid requested, if one failed to be found it will return with the rest of the successful uuids

| Key | Value | Notes |
|:--:|:--:|:--:|
| uuids | uuid1,uuid2,etc | Required |

#### Server Response on Success
Returns status 200 with metadata structured like the [Websocket batch](https://github.com/Bob620/gazou-server/wiki/Websocket-Protocol-1.0.x#getbatch)

## search/datemodified
#### (Client -> Server)
**GET** */search/datemodified*

Same setup as [Websocket search/dateModified](https://github.com/Bob620/gazou-server/wiki/Websocket-Protocol-1.0.x#searchdatemodified)

| Key | Value | Notes |
|:--:|:--:|:--:|
| min | Number | Required |
| max | Number | Required |
| count | Number |  |
| startposition | Number |  |

#### Server Response on Success
Returns status 200

## search/dateadded
#### (Client -> Server)
**GET** */search/dateadded*

Same setup as [Websocket search/dateAdded](https://github.com/Bob620/gazou-server/wiki/Websocket-Protocol-1.0.x#searchdateadded)

| Key | Value | Notes |
|:--:|:--:|:--:|
| min | Number | Required |
| max | Number | Required |
| count | Number |  |
| startposition | Number |  |

#### Server Response on Success
Returns status 200

## search/artist
#### (Client -> Server)
**GET** */search/artist*

Same setup as [Websocket search/artist](https://github.com/Bob620/gazou-server/wiki/Websocket-Protocol-1.0.x#searchartist)

| Key | Value | Notes |
|:--:|:--:|:--:|
| name | * | Required |
| count | Number |  |
| startposition | Number |  |

#### Server Response on Success
Returns status 200

## search/tags
#### (Client -> Server)
**GET** */search/tags*

Same setup as [Websocket search/tags](https://github.com/Bob620/gazou-server/wiki/Websocket-Protocol-1.0.x#searchtags)

| Key | Value | Notes |
|:--:|:--:|:--:|
| tags | tag1,tag2,etc | Required |
| count | Number |  |
| startposition | Number |  |

#### Server Response on Success
Returns status 200
