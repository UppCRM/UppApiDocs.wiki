#Create Account

**Url** - https://v2.upp.io/rest/v1/accounts/  
**Method** - POST 

##Parameters   

| Attributes        	| Type         		| Value 					|	Description					| Required		|
| ------------------	|--------------		| -------------------------	|----------------------------		|-------------	|
| companyName  		| string  			|   Account1             	| Name of the company				|	Optional		|
| name				| string       		|    acc1					| Name of the account				|	Yes 			|
| email				| string       		|    acc1@demo.com			| Email of the account				|	Yes 			|
| phone				| number       		|    +31-123-456-789		| Phone number 					|	Yes			|
| address.street		| string				|    Gabberstraat street		| Street							|	Optional		|
| address.streetNumber	| string				|    32B					| Street Number					|	Optional		|
| address.postcode		| string				|    3283BV				| Postcode						|	Optional		|
| address.city			| string				|    Amsterdam				| City							|	Optional		|
| address.country		| string				|    Nederlands			| Country							|	Optional		|
| noDeals	     		| number       		|    5					| Number of deals					|	Optional		|
| noActivity			| number       		|    4					| Number of Activity				|	Optional		|
| noContacts	     	| number       		|    2					| Number of contacts				|	Optional		|


##Description

This API call creates a new account with the given name and email.    

##Example
Url - https://v2.upp.io/rest/v1/accounts/ 

###Request:
	//header
	{
		"api_key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
	}
	//data
	{
		"companyName": "Account1",
		"name": "acc1",
		"email": "account1@demo.com",
		"phone": "+31-123-456-789",
		"image": "account1.png",
		"address": {  
			"street": "Gabberstraat",
			"streetNumber": "32B",
			"postcode": "3283BV",
			"city": "Amsterdam",
			"country": "Nederlands"
		},
		"noDeals":"5",
		"noActivity": "4",
		"noContacts": "2"
		"customFields": [
			{
				"identifier": "transactionsThisMonth",
				"value": 20
			}
		],
	}

###Response:
	{ 
		"success": true,
		"errors": null,
		"result":{
			"id": "57ca918140bb1e44a22d0fbd",
			"companyName": "Account1",
			"name": "acc1",
			"email": "account1@demo.com",
			"phone": "020-120 392",
			"image": "account1.png",
			"address": {
				"street": "Gabberstraat",
				"streetNumber": "32B",
				"postcode": "3283BV",
				"city": "Amsterdam",
				"country": "Nederlands"
			},
			"noDeals":"5",
			"noActivity": "4",
			"noContacts": "2",
			"customFields": [ 
				{
					"identifier": "transactionsThisMonth",
					"value": "20" 
				}
			],
		}
	}

##Errors

For example, if the name of an account is not specified, error will be shown as, 

####Request
	//header
	{
		"api_key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
	}
	//data
	{
		"name": "" 
	}

###Response

	{
		"result": "",
		"errors": [
			"Name is required field"
		]
		"success": 0
	} 

##Error Messages

The possible errors for this API calls are listed below.

|	Errors   							|	Explanation																										|
| ------------------					|------------------------------------------------------------------------------------------											|
|	Company name is required	field		|	For an account, company name is required field, if company name is not specified error will occur.									|
| 	Name is required field				|	Accout name is mandatory, if the user doesnt enter the name error will be displayed.												|
| 	Name already exist					|	Account name is unqiue, if an user enter existing account name, error will be displayed.											|
| 	Invalid email			 			|	If an user enter invalid email format, error will occur. eg - account@demo.com													|
|	Email is required					|	For an account, email is required and if it is not specifed, error will be displayed.											|
|	Email already exist					|	In account, email is unique, if an user enter existing email error will occur.													|
|	Invalid phone number				|	If phone number exceeds more than 11 characters, error will be displayed. Phone number can have maximum of 11 characters. eg - +31123456789	|
| 	Phone number is required	field		|	Phone number for an account is mandatory, if phone number field is not specified, error will be displayed.        						|
|	Invalid deals						|	Deals can have +ve integer value or 0. If -ve value is specified, error will be displayed.										|
|	Invalid activity					|	An activity can have +ve integer value and 0, but not -ve value. If -ve value is entered, error will be displayed.						|
|	Invalid contacts					|	Contacts can either +ve integer value or 0, but not -ve value. If -ve value is specified, error will occur.							|
|	Invalid API KEY					|	If the generated API KEY and the API KEY that is specified doesnt match, then it results in Invalid API KEY							|








