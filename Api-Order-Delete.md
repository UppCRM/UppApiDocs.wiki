#Delete Order

**Url** - https://v2.upp.io/rest/v1/orders/:id  

**Method** - DELETE 

##Parameters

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

##Description

This API call deletes the specified order. 

##Example

Url - https://v2.upp.io/rest/v1/orders/58a6b00d4de5a8611522948c

###Request

	//header
	{
		"api_key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
	}


###Response

Order will be deleted successfully.

##Errors

For example, if the order id is not valid, error will be shown as,  

Url - https://v2.upp.io/rest/v1/orders/58a6b00d41522948c 

###Request

	//header
	{
		"api_key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
	}

###Response

	{
		"result": "",
		"errors": [
			"Invalid id"
		]
		"success": 0
	} 

##Error Messages

The possible errors for this API calls are listed below.

|	Errors      				|				Explanation																	|
| ------------------			|------------------------------------------------------												|
| 	Invalid id				|  If the given id is not valid, error will be displayed.       	 										|
| 	Id is required	field		|  To delete an order, id is required. If id is not specified, it results in error      					|
| 	Invalid API KEY			|  If the generated API KEY and the API KEY that is specified doesnt match, then it results in Invalid API KEY	|


