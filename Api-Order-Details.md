# get Order Details

**Url** - https://app.upp.io/rest/v1/orders/:id  

**Method** - GET   

## parameters

| Attributes		| Type			| Value					|	Description			| Required		|    
| ------------------|--------------	| --------------------------	|-----------------------		|-------------		|  
| id		          | Integer			| 58a6b00d4de5a8611522948c  	| Order id        			|	Optional		| 
| statusPayment	| string			|   Open                   	| Status of the payment		|	Yes 			|  
| identifier		| string  		|    ORD-1				| Identifier of the order	|	Optional		|  
| title			| string       	|    Order1				| Title of the order		|	Yes			|  
| orderValueExcl	| string       	|    € 10.-				| Order value excluding vat	|	Optional		|  
| orderValueIncl	| string       	|    €12.10				| Order value Including vat	|	Optional		|  
| description	     | string       	|    Loreum ipsum dolar 		| Order Description			|	Optional		|  
| orderValueVat	| string			|    21 					| Vat level of the order		|	Yes 			|
| noProducts		| number			|    12  					| No of products			|	Optional		|
| accountId		| id				|    1  					| Account id of the order	|	Optional		|
| priceExclVat		| number			|    45 					| Order price excluding vat	|	yes			|

## description

This API calls returns the details of the specified order. 

## example

Url - https://app.upp.io/rest/v1/orders/58a6b00d4de5a8611522948c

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
			"statusPayment": "Open",
			"identifier": "ORD-1",
			"uniqueNumber": 1,
			"orderValueExcl": "€ 10.-",
			"orderValueVat": "21",
			"orderValueIncl": "€12.10",
			"priceExclVat":"45",
			"accountId": context.account[0],
			"description": "Loreum ipsum dolar sit amet",
			"teamId": context.team[0],
			"title": "Order1",
			"noProducts": "12",
			"createdOn": createdDate,
			"modifiedOn": createdDate,
			"customFields": [
				{
					identifier: "transactionsThisMonth",
					value: 20
				}
			],
		}

	}

## errors

For example, if order id is not valid, error will be shown as, 

Url - https://app.upp.io/rest/v1/orders/58a6b00d41522948c 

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
| 	Id is required	field		|  To delete an order, id is required. If id is not specified, it results in error      					|
| 	Invalid API KEY			|  If the generated API KEY and the API KEY that is specified don't match, then it results in invalid API KEY	|

