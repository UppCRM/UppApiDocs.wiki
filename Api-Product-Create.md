# create Product

**Url** - https://app.upp.io/rest/v1/products/   

**Method** - POST 

## parameters

| Attributes        | Type         	| Value 					|	Description			| Required		|
| ------------------|-------------		| -------------------------	|----------------------------	|-------------		|
| statusProduct     | string			|   active, inactive          | Status of the product		|	Optional		|
| identifier		| string			|    PRO-1				| Identifier of the product	|	Optional		|
| title			| string       	|    Product1				| title of the product		|	Yes			|
| priceExclVat		| double       	|    45.20				| product price excl vat		|	Yes  		|
| orderValueExcl	| string       	|    € 10.-				| Order value excluding vat	|	Optional		|
| orderValueIncl	| string       	|    €12.10				| Order value Including vat	|	Optional		|
| description	     | string       	|    Loreum ipsum dolar 		| Product Description		|	Optional		|

## description

This API call create a new product with given details. 

## example

Url - https://app.upp.io/rest/v1/products

### request

	//header
	{
		"api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
	}
	//data
	{
		"statusProduct": "Draft",
		"identifier": "PRO-1",
		"uniqueNumber": 1,
		"priceExclVat": "45.20",
		"title": "Product1",
		"orderValueExcl": "€ 10.-",
		"orderValueVat": "21",
		"orderValueIncl": "€12.10",
		"description": "Loreum ipsum dolar sit amet",
		"teamId": context.team[0],
		"customFields": [
			{
				identifier: "transactionsThisMonth",
				value: 20
			}
		],
	}

### response
	{
		"success": true,
		"errors": null,
		"result": {
			"id": 58a6b00d4de5a8611522948c,
			"statusProduct": "Draft",
			"identifier": "PRO-1",
			"uniqueNumber": 1,
			"priceExclVat": "45.20",
			"title": "Product1",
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
		}

	}

## errors

For example, if title of the product is not entered and if the price is not valid, error will be shown as,

### request

	//header
	{
		"api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
	}
	//data
	{
		
		"priceExclVat": "-45.20",
		"title": ""
	}


### response
	
	{
		"result": "",
		"errors": [
			"Invalid price excluding vat",
			"Title is required field"
		]
		"success": 0
	} 

## error Messages

The possible errors for this API call are listed below.

|	Errors       					| Explanation																							|
| ------------------				|------------------------------------------------------														|
| 	Title is required field			|  For a product, title is mandatory. If title is not specified error will be displayed.								|
| 	Price excluding Vat is required	|  Price excluding vat is the required field and if it is not specified, error will be displayed.						|
| 	Invalid price excluding vat		|  Price excluding vat accepts +ve values. If -ve values are specified, it results in error.  							|
| 	Invalid product status			|  The status of the product is either active or inactive. If the status is not a valid status, then it results in error.	|
| 	Invalid teamid					|  Team id should be valid. If it is not a valid team id it results in error. eg -  context.team[0]						|
| 	Invalid API KEY				|  If the generated API KEY and the API KEY that is specified don't match, then it results in invalid API KEY			|






