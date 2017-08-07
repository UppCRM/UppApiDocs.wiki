# get Account Details

**Url** - https://app.upp.io/rest/v1/accounts/:id  
**Method** - GET  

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

This API call returns the full details of the specified account.

## example
Url - https://app.upp.io/rest/v1/accounts/58a6b00d4de5a8611522948c

### request
	//header
	{
		"api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
	}

### response
	{
   "errors" : null,
   "result" : {
      "noActivity" : 0,
      "email" : "info@example.com",
      "latitude" : 52.3718232,
      "phones" : [
         {
            "label" : "Mobile",
            "value" : "0600000000"
         },
         {
            "value" : "0600000000",
            "label" : "Work"
         }
      ],
      "companyName" : "Name company",
      "address" : {
         "country" : "Country",
         "streetNumber" : "Number",
         "street" : "Streetname",
         "countryName" : "Country",
         "city" : "Cityname",
         "title" : "Address"
      },
      "addresses" : [
         {
            "country" : "Country",
            "streetNumber" : "Number",
            "street" : "Streetname",
            "countryName" : "Country",
            "title" : "Address",
            "city" : "Cityname"
         }
      ],
      "image" : "274bb2d0-c47d-4f17-b7f6-bba81e84b79f.png",
      "createdOn" : "2017-03-23T08:51:19.413Z",
      "imageUrl" : "image.png",
      "assigneeId" : "58ca74ad17e7391b7b5b7a8f",
      "modifiedOn" : "2017-07-25T20:05:18.862Z",
      "emails" : [
         {
            "value" : "info@example.com",
            "label" : "Work"
         },
         {
            "label" : "Home",
            "value" : "info@example.com"
         }
      ],
      "customFields" : {
         "Type" : "",
         "AppVersion" : "7",
         "MB'sverbruik" : ""
      },
      "id" : "58d38c87d05aa8584d707763",
      "name" : "Name",
      "noDeals" : 0,
      "displayName" : "Name",
      "tags" : [
         {
            "text" : "ddd"
         },
         {
            "text" : "wq"
         }
      ],
      "noContacts" : 0,
      "longitude" : 4.8970084,
      "teamId" : "58cbd55320795e5fb114b51a",
      "isArchived" : false
   },
   "success" : true
}


## errors

For example, if the id of an account is not valid, error will be shown as,  

Url - https://app.upp.io/rest/v1/accounts/58a68611522b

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

### error Messages

The possible errors for this API call are listed below.

|	Errors      				|				Explanation																	|
| ------------------			|------------------------------------------------------												|
| 	Invalid id				|  If the given id is not valid, error will be displayed.       	 										|
| 	Id is required	field		|  To get details of an account, id is required. If id is not specified, it results in error      					|
| 	Invalid API KEY			|  If the generated API KEY and the API KEY that is specified don't match, then it results in invalid API KEY	|
