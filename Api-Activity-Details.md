# get Activity Details

**Url** - https://app.upp.io/rest/v1/activity/:id  

**Method** - GET 

## parameters

| Attributes        | Type         		| Value 					|	Description					| Required		|
| ------------------|--------------		| -------------------------	|----------------------------			|-------------		|
| id		          | id      			| 58a6b00d4de5a8611522948c	| Activity id        				|	Optional		|
| teamid  		| id  				| 00d4de5a58a6b862948c1152    | Team id of an activity				|	Yes 			|
| userid			| id       			| 654654gfgsd4fgsdf			| User id of an activity				|	Yes 			|
| accountId		| id       			|    context.user[0]		| Account id of an activity			|	Optional		|
| parentId		| id       			|    5a8611522948c			| Parent id of an activity			|	Optional		|
| parentType		| string 				|    parentType1			| Parent type of an activity			|	Optional		|
| objectType	     | string       		|    objectType1			| Object type of an activity			|	Optional		|
| objectid	     | id       			|    d4de5a8				| Object id of an Activity			|	Optional		|
| title	     	| string       		| title1					| Title of an activity				|	Optional		|
| summary	     	| string       		| Loreum ipsum dolar sit		| Summary of an activity				|	Optional		|
| fileName	     | string       		| filename1				| Filename of an activity			|	Optional		|
| type	     	| string       		| type1					| Type of an activity				|	Optional		|
| activityDate	     | date       			| 215454fgfdgs1d54			| Date of an activity				|	Optional		|

## description

This API call returns the details of the specified activity. 

## example

Url - https://app.upp.io/rest/v1/activity/:58a6b00d4de5a8611522948c

### request

	//header
	{
		"api-key": "pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8"
	}

### response

	{
		"success": true,
		"errors": null,
		result": {
			"id": "58a6b00d4de5a8611522948c",
			"teamid": "00d4de5a58a6b862948c1152",
			"userid": "654654gfgsd4fgsdf",
			"accountId": "context.user[0]",
			"parentId": "5a8611522948c",
			"parentType": "parentType1",
			"objectType": "objectType1",
			"objectid": "d4de5a8",
			"title": "title1",
			"summary": "Loreum ipsum dolar sit",
			"fileName": "filename1",
			"type": "type1",
			"activityDate": "365646516345"
		}
	}

## errors

For example, if an id of an activity is not valid, error will be shown as,    

Url - https://app.upp.io/rest/v1/activity/:58a6b00d41522948c 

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

## error Message

The possible errors for this API call are listed below.

|	Errors      				|				Explanation																	|
| ------------------			|------------------------------------------------------												|
| 	Invalid id				|  If the given id is not valid, error will be displayed.       	 										|
| 	Id is required	field		|  To delete an activity, id is required. If id is not specified, it results in error      					|
| 	Invalid API KEY			|  If the generated API KEY and the API KEY that is specified don't match, then it results in invalid API KEY	|


