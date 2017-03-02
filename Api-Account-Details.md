#Get Account Details

**Url** - https://v2.upp.io/rest/v1/accounts/:id  
**Method** - GET  

##Parameters

| Attributes        	| Type         	| Value 					|	Description					| Required		|
| ------------------	|--------------	| -------------------------	|----------------------------			|-------------		|
| id		          	| Integer      	| 58a6b00d4de5a8611522948c	| Account id        				|	Optional		|
| companyName  		| string  		|   Account1             	| Name of the company				|	Optional		|
| name				| string       	|    acc1					| Name of the account				|	Yes 			|
| email				| string       	|    acc1@demo.com			| Email of the account				|	Yes 			|
| phone				| number       	|    +31-123-456-789		| Phone number 					|	Yes			|
| address.street		| string			|    Gabberstraat street		| Street							|	Optional		|
| address.streetNumber	| string			|    32B					| Street Number					|	Optional		|
| address.postcode		| string			|    3283BV				| Postcode						|	Optional		|
| address.city			| string			|    Amsterdam				| City							|	Optional		|
| address.country		| string			|    Nederlands			| Country							|	Optional		|
| noDeals	     		| number       	|    5					| Number of deals					|	Optional		|
| noActivity			| number       	|    4					| Number of Activity				|	Optional		|
| noContacts	     	| number       	|    2					| Number of contacts				|	Optional		|

##Description

This API call returns the full details of the specified account. 

##Example
Url - https://v2.upp.io/rest/v1/accounts/58a6b00d4de5a8611522948c 

###Request
	//header
	{
		"api_key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
	}

###Response
	{
		"success": true,
		"errors": null,
		"result":{
			"id":"58a6b00d4de5a8611522948c",
			"companyName": "Account3",
			"name": "acc3",
			"email": "account3@demo.com",
			"phone": "+31-123-456-789",
			"image": "account3.png",
			"address": {
				"street": "Gabberstraat",
				"streetNumber": "32B",
				"postcode": "3283BV",
				"city": "Amsterdamn",
				"country": "Nederlands"
			},
			"noDeals":"5",
			"noActivity": "4",
			"noContacts": "2",
			"customFields": [
				{
					"identifier": "transactionsThisMonth",
					"value": 50
				}
			],
			"createdOn": "ISODate("2016-09-03T09:01:53.354Z")",
			"modifiedOn": "ISODate("2016-09-03T09:01:53.354Z")"
		}
	}


##Errors

For example, if the id of an account is not valid, error will be shown as,  

Url - https://v2.upp.io/rest/v1/accounts/58a68611522b 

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

###Error Messages

The possible errors for this API call are listed below.

|	Errors      				|				Explanation																	|
| ------------------			|------------------------------------------------------												|
| 	Invalid id				|  If the given id is not valid, error will be displayed.       	 										|
| 	Id is required	field		|  To get details of an account, id is required. If id is not specified, it results in error      					|
| 	Invalid API KEY			|  If the generated API KEY and the API KEY that is specified doesnt match, then it results in Invalid API KEY	|


