# Get Product

**Url** - https://app.upp.io/rest/v1/products        

**Method** - GET  

## Parameters

| Attributes        | Type         	| Value 					|	Description			| Required		|
| ------------------|:--------------:	| -------------------------:	|----------------------------:|-------------:	|
| id		          | Integer      	| 58a6b00d4de5a8611522948c	| Product id        		|	Optional		|
| statusProduct     | string 			|   active, inactive          | Status of the product		|	Optional		|
| identifier		| string			|    PRO-1				| Identifier of the product	|	Optional		|
| title			| string       	|    Product1				| title of the product		|	Yes			|
| priceExclVat		| double       	|    45.20				| product price excl vat		|	Yes  		|
| orderValueExcl	| string       	|    € 10.-				| Order value excluding vat	|	Optional		|
| orderValueIncl	| string       	|    €12.10				| Order value Including vat	|	Optional		|
| description	     | string       	|    Loreum ipsum dolar 		| Product Description		|	Optional		|


## Description

This API call returns the list of all the products. 

## Example

Url - https://app.upp.io/rest/v1/products

### Response
	{
		"success":true,
		"errors":null,
		"result":{
			"data":[{
				"id": 58a6b00d4de5a8611522948c, 
				"statusProduct": "Draft",
				"identifier": "PRO-1",
				"uniqueNumber": 1,
				"priceExclVat": "45.20",
				"title": "product1",
				"orderValueExcl": "€ 10.-",
				"orderValueVat": "21",
				"orderValueIncl": "€12.10",
				"description": "Loreum ipsum dolar sit amet",
				"teamId": context.team[0],
				"createdOn": 012365,
				"modifiedOn": 963250,
				"customFields": [
					{
						identifier: "transactionsThisMonth",
						value: 20
					}
				],
			},{
				"id": 58a6b00d4de5a8611522948d,
				"statusProduct": "Draft",
				"identifier": "PRO-2",
				"uniqueNumber": 2,
				"priceExclVat": "45.20",
				"title": "product2",
				"orderValueExcl": "€ 20.-",
				"orderValueVat": "25",
				"orderValueIncl": "€20.10",
				"description": description,
				"teamId": context.team[1],
				"createdOn": 524130,
				"modifiedOn": 521463,
				"customFields": [
					{
						identifier: "transactionsThisMonth",
						value: 20
					}
				],
			},{
				"id": 547htyun521dfth102hyt24h,
				"statusProduct": "Draft",
				"identifier": "PRO-3",
				"uniqueNumber": 3,
				"priceExclVat": "45.20",
				"title": "product3",
				"orderValueExcl": "€ 30.-",
				"orderValueVat": "32",
				"orderValueIncl": "€22.10",
				"description": description,
				"teamId": context.team[2],
				"createdOn": 789654,
				"modifiedOn": 456981,
				"customFields": [
					{
						identifier: "transactionsThisMonth",
						value: 20
					}
				],
			}],
			"total":0,
			"limit":0,
			"skip":0
		}
	}

## Errors

For example, if API KEY is not valid, error will be shown as,

Url - https://app.upp.io/rest/v1/products/ 

### Request

	//header
	{
		"api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
	}

### Response

	{
		"result": "",
		"errors": [
			"Invalid API KEY"
		]
		"success": 0
		 
	}

## Error Messages

The possible errors for this API call is listed below.

|	Errors      				|				Explanation																	|
| ------------------			|------------------------------------------------------												|
| 	Invalid API KEY			|  If the generated API KEY and the API KEY that is specified don't match, then it results in invalid API KEY	|
