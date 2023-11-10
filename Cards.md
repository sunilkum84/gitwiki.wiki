## Create Card
Creates card based on provided params.

### Authentication
Requires session cookie.

### URL
`POST /cards`
	
### Request Form Data
| Parameter |   Type  | Description | Requirement Type |
| --- | --- | --- | --- |
| list_id | integer | ID of the list that owns the card. | Required |
| name | string | Desired name of the card being created. | Required |
| content | string | Desired content of the card being created. | Optional |

### _Example Request_
    let formData = new FormData();
	formData.append(card["list_id"], 1);
	formData.append(card["name"], "My Card");
	formData.append(card["content"], "My Content");

    fetch(`http://localhost:3000/cards`, {
        credentials: 'include',
        method: 'post',
        body: formData
    }).then(response => response.json())
      .then(json => ...);

### Response Parameters
| Parameter |   Type  | Description |
| --- | --- | --- |
| card_id | integer | ID of the card that was created. |
| list_id | integer | ID of the list that owns the card. |
| name | string | Name of the card. |
| content | string | Content of the card. |

### _Example Response_
	{
		"card_id": 1, "list_id": 1, "name": "My Card", "content": "My Content"
	}

***

## Index Cards
Shows all cards belonging to a list.

### Authentication
Requires session cookie.

### URL
`GET /cards`

### Request Form Data
| Parameter |   Type  | Description | Requirement Type |
| --- | --- | --- | --- |
| list_id | integer | ID of the list that owns the cards. | Required |

### _Example Request_
    let formData = new FormData();
	formData.append(card["list_id"], 1);

    fetch(`http://localhost:3000/cards`, {
        credentials: 'include',
        method: 'get',
        body: formData
    }).then(response => response.json())
      .then(json => ...);

### Response
| Parameter |   Type  | Description |
| --- | --- | --- |
| card_id | integer | ID of the requested card. |
| list_id | integer | List ID of the requested card. |
| name | string | Name of the requested card. |
| content | string | Content of the requested card. |

### _Example Response_
	[
		{
			"card_id": 1,
			"list_id": 1,
			"name": "My Card",
			"content": "My Content"
		},
		{
			"card_id": 2,
			"list_id": 1,
			"name": "My Second Card",
			"content": "My Content"
		}
	]

***

## Show Card
Shows specific card.

### Authentication
Requires session cookie.

### URL
`GET /cards/:card_id`

### Request Form Data
None.

### _Example Request_
    fetch(`http://localhost:3000/cards/1`, {
        credentials: 'include',
        method: 'get',
    }).then(response => response.json())
      .then(json => ...);

### Response
| Parameter |   Type  | Description |
| --- | --- | --- |
| card_id | integer | ID of the requested card. |
| list_id | integer | List ID of the requested card. |
| name | string | Name of the requested card. |
| content | string | Content of the requested card. |

### _Example Response_
	{
		"card_id": 1,
		"list_id": 1,
		"name": "My Card",
		"content": "My Content"
	}

***

## Update Card
Updates specific card.

### Authentication
Requires session cookie.

### URL
`PUT /cards/:card_id`

### Request Form Data
| Parameter |   Type  | Description | Requirement Type |
| --- | --- | --- | --- |
| list_id | integer | ID of the list that owns the card. | Optional |
| name | string | Desired name of the card being updated. | Optional |
| content | string | Desired content of the card being updated. | Optional |

### _Example Request_
    let formData = new FormData();
	formData.append(card["list_id"], 1);
	formData.append(card["name"], "Updated Name");
	formData.append(card["content"], "Updated Content");

    fetch(`http://localhost:3000/cards/1`, {
        credentials: 'include',
        method: 'put',
        body: formData
    }).then(response => response.json())
      .then(json => ...);

### Response
| Parameter |   Type  | Description |
| --- | --- | --- |
| card_id | integer | ID of the requested card. |
| list_id | integer | List ID of the requested card. |
| name | string | Name of the requested card. |
| content | string | Content of the requested card. |

### _Example Response_
	{
		"card_id": 1,
		"list_id": 1,
		"name": "Updated Name",
		"content": "Updated Content"
	}

***

## Destroy Card
Destroys specific card.

### Authentication
Requires session cookie.

### URL
`DELETE /cards/:card_id`

### Request Form Data
None.

### _Example Request_
    fetch(`http://localhost:3000/cards/1`, {
        credentials: 'include',
        method: 'delete',
    }).then(response => response.json())
      .then(json => ...);

### Response
None.

***