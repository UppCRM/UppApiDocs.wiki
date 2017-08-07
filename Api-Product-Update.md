# update Product

**Url** - https://app.upp.io/rest/v1/products/:id  

**Method** - PUT 

## parameters

| Attributes        | Type         	| Value 					|	Description			| Required		|
| ------------------|--------------	| -------------------------	|----------------------------	|-------------		|
| id		          | Integer      	| 58a6b00d4de5a8611522948c	| Product id        		|	Optional		|
| statusProduct     | string 			|   active, inactive          | Status of the product		|	Optional		|
| identifier		| string			|    PRO-1				| Identifier of the product	|	Optional		|
| title			| string       	|    Product1				| title of the product		|	Yes			|
| priceExclVat		| double       	|    45.20				| product price excl vat		|	Yes  		|
| orderValueExcl	| string       	|    € 10.-				| Order value excluding vat	|	Optional		|
| orderValueIncl	| string       	|    €12.10				| Order value Including vat	|	Optional		|
| description	     | string       	|    Loreum ipsum dolar 		| Product Description		|	Optional		|


## description

This API call updates the details of the specified product.  

Only the attributes that requires an update can be passed as an request

## example

Url - https://app.upp.io/rest/v1/products/58a6b00d4de5a8611522948c

### request

	//header
	{
		"api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
	}
	//data
	{
		"title": "product1",
		"orderValueExcl": "€ 10.-", 
		"orderValueVat": "21"
	}

### response

	{
		"success": true,
		"errors": null, 
		"result":{
			"data":[{
				"id": "58a6b00d4de5a8611522948c",
				"title": "product1",
				"orderValueExcl": "€ 10.-",
				"orderValueVat": "21"
			}]
		}
	}

## errors

For example, if id is not valid and existing title is entered, error will be shown as,

Url - https://app.upp.io/rest/v1/products/58a6b08611522948c

### request

	//header
	{
		"api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8 
	}
	//data
	{
		"title": "product1"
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

The possible error for this API call are listed below.

|	Errors       					| Explanation																							|
| ------------------				|------------------------------------------------------														|
| 	Invalid id						|  If the given id is not valid, error will be displayed.       	 												|
| 	Id is required	field			|  To update the details of the product, id is required. If id is not specified, it results in error      					|
| 	Title is required field			|  For a product, title is mandatory. If title is not specified error will be displayed.								|
| 	Price excluding Vat is required	|  Price excluding vat is the required field and if it is not specified, error will be displayed.						|
| 	Invalid price excluding vat		|  Price excluding vat accepts +ve values. If -ve values are specified, it results in error.  							|
| 	Invalid product status			|  The status of the product is either active or inactive. If the status is not a valid status, then it results in error.	|
| 	Invalid teamid					|  Team id should be valid. If it is not a valid team id it results in error. eg -  context.team[0]						|
| 	Invalid API KEY				|  If the generated API KEY and the API KEY that is specified don't match, then it results in invalid API KEY			|


