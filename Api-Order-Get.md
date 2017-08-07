# get Order

**Url** - https://app.upp.io/rest/v1/orders  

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

This API call returns the list of all the orders. 

## example

Url - https://app.upp.io/rest/v1/orders


### response
	{
		"success":true,
		"errors":null,
		"result":{
			"data":[{
				"id": 58a6b00d4de5a8611522948c,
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
				"createdOn": 785412,
				"modifiedOn": 852369,
				"customFields": [
					{
						identifier: "transactionsThisMonth",
						value: 20
					}
				],
			},{
				"id": 58a6b00d4de5a8611522948d,
				"statusPayment": "Open",
				"identifier": "ORD-2",
				"uniqueNumber": 2,
				"orderValueExcl": "€ 20.-",
				"orderValueVat": "25",
				"orderValueIncl": "€22.10",
				"accountId": context.account[1],
				"description": "Loreum ipsum dolar sit amet",
				"teamId": context.team[1],
				"title": "Order2",
				"noProducts": "20",
				"createdOn": 125478,
				"modifiedOn": 320145,
				"customFields": [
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

Url - https://app.upp.io/rest/v1/orders/ 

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

