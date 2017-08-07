# get Ticket Details

**Url** - https://app.upp.io/rest/v1/tickets/:id  

**Method** - GET 

## parameters

| Attributes        | Type         	| Value 							|	Description			| Required		|
| ------------------|--------------	| ----------------------------------	|----------------------------	|-------------		|
| id		          | Integer      	| 58a6b00d4de5a8611522948c			| Ticket id        			|	Optional		|
| accountId    	| id 			|   context.account[0]				| account id for ticket		|	Optional		|
| identifier		| string			|    TIC-1						| Identifier of the ticket	|	Optional		|
| title			| string       	|    Ticket1						| Title of the ticket		|	Yes 			|
| statusTicket		| id 			|  1.New, 2.open, 3.pending, 4.closed	| Ticket status 			|	Optional		|
| description	     | string       	|    Loreum ipsum dolar 				| Ticket Description		|	Optional		|
| priorityTicket	| id 			|  1.Normal, 2.longterm, 3.high		| Ticket priority 			|	Optional		|

## description

This API call returns the details of the specified ticket.  

## example

Url - https://app.upp.io/rest/v1/tickets/58a6b00d4de5a8611522948c

### request

	//header
	{
		"api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
	}

### response

	{
		"success": true,
		"errors": null,
		"result": {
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
		}
	}

## errors

For example, if id is not valid, error will be shown as, 

Url - https://app.upp.io/rest/v1/tickets/58a6b00d41522948c 

### request

	//header
	{
		"api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
	}

### response
	
	{
		"result": "",
		"errors": [
			"Invalid id" 
		]
		"success": 0
	}
	

## error Messages

The possible errors for this API call are listed below.

|	Errors      				|				Explanation																	|
| ------------------			|------------------------------------------------------												|
| 	Invalid id				|  If the given id is not valid, error will be displayed.       	 										|
| 	Id is required	field		|  To get the details of ticket, id is required. If id is not specified, it results in error      					|
| 	Invalid API KEY			|  If the generated API KEY and the API KEY that is specified don't match, then it results in invalid API KEY	|

