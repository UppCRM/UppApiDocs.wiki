Delete Product

**Url** - https://app.upp.io/rest/v1/products/:id  

**Method** - DELETE 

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

This API call deletes the specified product.

## example

Url - https://app.upp.io/rest/v1/products/58a6b00d4de5a8611522948c  

### request

	//header
	{
		"api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
	}

### response

Product will be deleted successfully.  

## errors

For example, if product id is not valid, error will be shown as, 

Url - https://app.upp.io/rest/v1/products/58a6b00d41522948c 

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

The possible errors for this API calls are listed below.

|	Errors      				|				Explanation																	|
| ------------------			|------------------------------------------------------												|
| 	Invalid id				|  If the given id is not valid, error will be displayed.       	 										|
| 	Id is required	field		|  To delete product, id is required. If id is not specified, it results in error      					|
| 	Invalid API KEY			|  If the generated API KEY and the API KEY that is specified don't match, then it results in invalid API KEY	|



