#Create Order

**Url** - https://v2.upp.io/rest/v1/orders/  

**Method** - POST 

##Parameters

| Attributes		| Type			| Value					|	Description			| Required		|    
| ------------------|--------------	| --------------------------	|-----------------------		|-------------		|  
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


##Description

This API call creates the new order with the given details.

##Example

Url - https://v2.upp.io/rest/v1/orders

###Request

	//header
	{
		"api_key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
	}
	//data
	{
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

###Response

	{
		"success": true,
		"errors": null,
		"result": {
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
			"title": "Hardware order",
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

##Errors

For example, if order title and price excluding vat is not entered, error will be shown as,

###Request

	//header
	{
		"api_key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
	}
	//data
	{
		"title": "",
		"priceExclVat":""
	}


###Response
	
	{
		"result": "",
		"errors": [
			"Title is required field",
			"Invalid priceExclVat"
		]
		"success": 0
	} 

##Error Messages

The possible errors for this API call are listed below.

|	Errors       					|	Explanation																						|
| ------------------				|------------------------------------------------------													|
| 	Title is required field			|  For an order title is required field. If the title is not specified, error will be displayed					|
| 	Price excluding Vat is required	|  Price excluding vat is mandatory for an order. If price is not entered, it results in error. eg: 45.20        		|
| 	Invalid price excluding vat		|  Price excluding vat value accepts only +ve values. If -ve values are entered, error will be displayed. eg: 55   	|
| 	Invalid product status			|  Order status should be either "active" or "Inactive". If product status is not selected, it results in error.        |
| 	Invalid teamid					|  If the team id is not valid, error will be displayed. eg -  context.team[0]									|
| 	Invalid product number			|  Product number should be +ve value. If it has -ve value, it results in error. eg: 12     						|
|	Invalid API KEY				|  If the generated API KEY and the API KEY that is specified doesnt match, then it results in Invalid API KEY		|

