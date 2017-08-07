# update Ticket

**Url** - https://app.upp.io/rest/v1/tickets/:id  

**Method** - PUT 

## parameters

| Attributes        | Type         	| Value 							|	Description			| Required		|
| ------------------|--------------	| ----------------------------------	|----------------------------	|-------------		|
| id		          | Integer      	| 58a6b00d4de5a8611522948c			| Ticket id        			|	Optional		|
| accountId    	| id 			|   context.account[0]				| account id for ticket		|	Optional		|
| identifier		| string			|    TIC-1						| Identifier of the ticket	|	Optional		|
| title			| string       	|    Ticket1						| Title of the ticket		|	Yes			|
| statusTicket		| id 			|  1.New, 2.open, 3.pending, 4.closed	| Ticket status 			|	Optional		|
| description	     | string       	|    Loreum ipsum dolar 				| Ticket Description		|	Optional		|
| priorityTicket	| id 			|  1.Normal, 2.longterm, 3.high		| Ticket priority 			|	Optional		|

## description

This API call updates the details of the specified ticket.  

Only the attributes that require an update can be passed as request.  

## example

Url - https://app.upp.io/rest/v1/tickets/58a6b00d4de5a8611522948c  

### request

	//header
	{
		"api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8 
	}
	//data
	{
		"statusTicket": "New",
		"title": "Ticket1"
	}

### response

	{
		"success": true,
		"errors": null,
		result": {
			"data":[{
				"id": "58a6b00d4de5a8611522948c",
				"statusTicket": "New",
				"title": "Ticket1"
			}]
		}
	} 

## errors

For example, if existing ticket title is entered and if ticket id is not valid, error will be shown as,

Url - https://app.upp.io/rest/v1/tickets/58a6b08611522948c

### request

	//header
	{
		"api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
	}
	//data
	{
		"title": "ticket1"
	}


### response

	{
		"result": "",
		"errors": [
			"Invalid id",
			"Title already exist"
		]
		"success": 0
	}  

## error Messages

The possible error for this API call is listed below.

|	Errors       					| Explanation																						|
| ------------------				|------------------------------------------------------													|
|	Invalid id					|   If the specified id is not valid, error will be displayed.												|
|	Id is required field			|  To update the details of the ticket, id is required. If id not specified, error will be displayed.			|
| 	Title is required field			|  To create a ticket, title is mandatory. If title is not specified, error will be displayed.						|
| 	Title already exist				|  Ticket title is uniqe, if the existing title is entered, error will be displayed.								| 									
|	Invalid ticket status			|  Ticket status can be open, pending, closed. If none of the ticket status is enabled, it results in error.			|
| 	Invalid ticket priorty			|  Ticket priority can be new, open, pending, closed. If none of the priority is selected, error will be displayed.	|
| 	Invalid teamid					|  Team id should be valid. If the entered team id is not valid, error will be displayed.eg -  context.team[0].		|
| 	Invalid API KEY				|  If the generated API KEY and the API KEY that is specified don't match, then it results in invalid API KEY.		|
