#Get Account

**Url** - https://v2.upp.io/rest/v1/accounts/  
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

This API call returns the list of all the accounts.

##Example

Url - https://v2.upp.io/rest/v1/accounts/      

###Response
	{
		"success": true,
		"errors": null,
		"result":{
			"data":[{
				"id": "58a6b00d4de5a86115229489",
				"companyName": "Account1",
				"name": "acc1",
				"email": "account1@demo.com",
				"phone": "+31-123-456-789",
				"image": "account1.png",
				"address": {
					"street": "Gabberstraat",
					"streetNumber": "32A",
					"postcode": "3283BV",
					"city": "Amsterdam",
					"country": "Nederlands"
				},
				"noDeals":"4",
				"noActivity": "3",
				"noContacts": "6",
				"customFields": [
					{
						identifier: "transactionsThisMonth",
						value: 20
					}
				],
				"createdOn": "ISODate("2016-09-03T09:01:53.354Z")",
				"modifiedOn": "ISODate("2016-09-03T09:01:53.354Z")"
			},{
				"id": "58a6b00d4de5a8611522948b",
				"companyName": "Account2",
				"name": "acc2",
				"email": "account2@demo.com",
				"phone": "+31-123-456-789",
				"image": "account2.png",
				"address": {
					"street": "Gabberstraat",
					"streetNumber": "32B",
					"postcode": "3283BV",
					"city": "Amsterdam",
					"country": "Nederlands"
				},
				"noDeals":"3",
				"noActivity": "4",
				"noContacts": "3",
				"customFields": [
					{
						identifier: "transactionsThisMonth",
						value: 50
					}
				],
				"createdOn": "ISODate("2016-09-03T09:01:53.354Z")",
				"modifiedOn": "ISODate("2016-09-03T09:01:53.354Z")"
			}],
			"total":2,
			"limit":0,
			"skip":0
		}
	}

##Errors

For example, if API KEY is not valid, error will be shown as,  

Url - https://v2.upp.io/rest/v1/accounts/ 

###Request
	//header
	{
		"api_key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
	}

###*Response
	{
		"result": "",
		"errors": [
			"Invalid API KEY" 
		]
		"success": 0
	} 

##Error Messages

The possible errors for this API call is listed below.

|	Errors      				|				Explanation																	|
| ------------------			|------------------------------------------------------												|
| 	Invalid API KEY			|  If the generated API KEY and the API KEY that is specified doesnt match, then it results in Invalid API KEY	|










	
	