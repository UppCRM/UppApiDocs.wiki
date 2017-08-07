# update Order

**Url** - https://app.upp.io/rest/v1/orders/:id  

**Method** - PUT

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

This API call updates the details of the specified order.  

Only the attributes that requires an update can be passed as an request.

## example

Url - https://app.upp.io/rest/v1/orders/58a6b00d4de5a8611522948c

### request

	//header
	{
		"api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
	}
	//data
	{
		"orderValueVat": "21",
		"orderValueIncl": "€12.10",
		"title": "Order1"
		"noProducts": "12"
	}

### response

	{
		"success": true,
		"errors": null,
		"result": {
			"data": [{
				"id": 58a6b00d4de5a8611522948c,
				"orderValueVat": "21",
				"orderValueIncl": "€12.10",
				"title": "Order1"
				"noProducts": "12"
			}]
		}
	}

## errors

For example, if the existing order title is specified, error will be shown as,

Url - https://app.upp.io/rest/v1/orders/58a6ba8611522948c

## request

	//header
	{
		"api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
	}
	//data
	{
		"title": "order1"
	}


### response

	{
		"result": "",
		"errors": [
			"Title already exist"
		}
	}

## error Messages

The possible errors for this API call are listed below.


|	Errors       					|	Explanation																					|
| ------------------				|------------------------------------------------------													|
| 	Invalid id					|  If the given id is not valid, error will be displayed.       	 											|
| 	Id is required	field			|  To update the details of an order, id is required. If id is not specified, it results in error.					|
| 	Title is required field			|  For an order title is required field. If the title is not specified, error will be displayed.					|
| 	Price excluding Vat is required	|  Price excluding vat is mandatory for an order. If price is not entered, it results in error. eg: 45.20        		|
| 	Invalid price excluding vat		|  Price excluding vat value accepts only +ve values. If -ve values are entered, error will be displayed. eg: 55   	|
| 	Invalid product status			|  Order status should be either "active" or "Inactive". If product status is not selected, it results in error.        |
| 	Invalid teamid					|  If the team id is not valid, error will be displayed. eg -  context.team[0]									|
| 	Invalid product number			|  Product number should be +ve value. If it has -ve value, it results in error. eg: 12     						|
|	Invalid API KEY				|  If the generated API KEY and the API KEY that is specified don't match, then it results in invalid API KEY.		|
