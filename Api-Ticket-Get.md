# get Ticket

**Url** - https://app.upp.io/rest/v1/tickets  

**Method** - GET  

## parameters

| Attributes        | Type         	| Value 							|	Description			| Required		|
| ------------------|-------------		| ----------------------------------	|---------------------------	|-------------		|
| id		          | Integer      	| 58a6b00d4de5a8611522948c			| Ticket id        			|	Optional		|
| accountId    	| id 			|   context.account[0]				| account id for ticket		|	Optional		|
| identifier		| string			|    TIC-1						| Identifier of the ticket	|	Optional		|
| title			| string       	|    Ticket1						| Title of the ticket		|	Yes 			|
| statusTicket		| id 			|  1.New, 2.open, 3.pending, 4.closed	| Ticket status 			|	Optional		|
| description	     | string       	|    Loreum ipsum dolar 				| Ticket Description		|	Optional		|
| priorityTicket	| id 			|  1.Normal, 2.longterm, 3.high		| Ticket priority 			|	Optional		|

## description

This API call returns the list of all the tickets.  

## example

Url - https://app.upp.io/rest/v1/tickets


### response

	{
		"success":true,
		"errors":null,
		"result":{
			"data":[{
				"id": "58a6b00d4de5a8611522948c",
				"statusTicket": "New",
				"title": "ticket1",
				"identifier": "TIC-1",
				"uniqueNumber": "1",
				"accountId": context.account[0],
				"description": "Loreum ipsum dolar sit amet",
				"teamId": context.team[0],
				"priorityTicket": "Normal",
				"createdOn": 458796,
				modifiedOn: 120456,
				customFields: [
					{
						identifier: "transactionsThisMonth",
						value: 20
					}
				],
			},{
				"id": "58a6b00d4de5a8611522948d",
				"statusTicket": "New",
				"title": "ticket2",
				"identifier": "TIC-2",
				"uniqueNumber": "2",
				"accountId": context.account[1],
				"description": description,
				"teamId": context.team[1],
				"priorityTicket": "Normal",
				"createdOn": 45780,
				modifiedOn: 25890,
				customFields: [
					{
						identifier: "transactionsThisMonth",
						value: 20
					}
				],
			}],
			"total":2,
			"limit":0,
			"skip":0
		}
	}

## errors

For example, if API KEY is not valid, error will be shown as,

Url - https://app.upp.io/rest/v1/tickets/ 

### request

	//header
	{
		"api-key": pLBhQ7ihuM0JXNVI7g58S2DaohZN6NULvKxQpKOskzE8
	}

### response

	{
		"result":"",
		"errors": [
			"Invalid API KEY" 
		]
		"success": 0
		
	}

## error Messages

The possible error for this API call is listed below.

|	Errors      				|				Explanation																	|
| ------------------			|------------------------------------------------------												|
| 	Invalid API KEY			|  If the generated API KEY and the API KEY that is specified don't match, then it results in invalid API KEY	|

