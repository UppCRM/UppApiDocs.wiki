# update Account

**Url** - https://app.upp.io/rest/v1/accounts/:id  
**Method** - PUT 

## parameters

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


## description

This API call updates the details of the specified account.      
Only the attributes that requires an update can be passed as an request.  

## example

Url - https://app.upp.io/rest/v1/accounts/58a6b00d4de5a8611522948c 
 
### request:
	//header 
	{
		"api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
	}
	//data
	{
		"name": "account1",
		"email": "account1@demo.com",
		"phone": "+311-123-456-789",
	}
	 										
### response:
	{
		"success": true,
		"errors": null,
		"result":{
			"data: "[{
				"id": 58a6b00d4de5a8611522948c,
				"name": "account1",
				"email": "account1@demo.com",
				"phone": "+31-123-456-789",
			}]
		}

	}

## errors

For example, if an existing email is entered and phone number is not valid, error will be shown as,   

Url - api.upp.io/rest/v1/accounts/58a6b0011522948c

#### request
	//header
	{
		"api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
	}
	//data
	{
		"email": "account1@demo.com",
		"phone": "+31-123-456-789110"
	}


### response

	{
		"result": "",
		"errors": [
			"Email already exist",	
			"Invalid phone number"
		]
		"success": 0 
	} 

## error Messages

The possible errors for this API calls are listed below.

|	Errors   							|	Explanation																										|
| ------------------					|------------------------------------------------------------------------------------------											|
|	Company name is required	field		|	For an account, company name is required field, if company name is not specified error will occur.									|
| 	Name is required field				|	Accout name is mandatory, if the user doesn't enter the name error will be displayed.												|
| 	Name already exist					|	Account name is unqiue, if an user enter existing account name, error will be displayed.											|
| 	Invalid email			 			|	If an user enter invalid email format, error will occur. eg - account@demo.com													|
|	Email is required					|	For an account, email is required and if it is not specifed, error will be displayed.											|
|	Email already exist					|	In account, email is unique, if an user enter existing email error will occur.													|
|	Invalid phone number				|	If phone number exceeds more than 11 characters, error will be displayed. Phone number can have maximum of 11 characters. eg - +31123456789	|
| 	Phone number is required	field		|	Phone number for an account is mandatory, if phone number field is not specified, error will be displayed.        						|
|	Invalid deals						|	Deals can have +ve integer value or 0. If -ve value is specified, error will be displayed.										|
|	Invalid activity					|	An activity can have +ve integer value and 0, but not -ve value. If -ve value is entered, error will be displayed.						|
|	Invalid contacts					|	Contacts can either +ve integer value or 0, but not -ve value. If -ve value is specified, error will occur.							|
|	Invalid API KEY					|	If the generated API KEY and the API KEY that is specified don't match, then it results in invalid API KEY							|
