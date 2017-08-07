# get Deal Details

**Url** - https://app.upp.io/rest/v1/deal/:id
  
**Method** - GET 

## parameters

| Attributes        | Type         		| Value 					|	Description					| Required		|
| ------------------|--------------		| -------------------------	|----------------------------			|-------------		|
| id		          | id      			|	58a6b00d4de5a8611522948c	| Deal id        					|	Optional		|
| title  			| string  			|	Sla + Crypton Upp 		| Deal title						|	Yes - unique	|
| accountId		| id       			|    context.user[0]		| Account id of deal				|	Optional		|
| pipelineId		| id       			|    545454				| Pipeline id of deal				|	Optional		|
| stageId			| id 				|    5645546				| Stage id of deal					|	Optional		|
| createdById	     | id       			|    4587					| Deal created by					|	Yes 			|
| status	     	| string       		|    New					| Status of deal					|	Optional		|
| value	     	| float       			|	50.20				| Deal value						|	Optional		|
| expectedValue	| float       			|	52.30				| Expected value of deal				|	Optional		|
| orderNumber	     | number       		|    05					| Order number of deal				|	Optional		|
| summary	     	| string       		|	summary1				| summary of deal					|	Optional		|
| closeDate	     | date       			|	465432112				| Close date of deal				|	Optional		|
| nextFollowupId	| id       			|	452					| Follow up id of deal				|	Optional		|

## description

This API call returns the details of the specified deal. 

## example

Url - https://app.upp.io/rest/v1/deal/58a6b00d4de5a8611522948c

### request

	//header
	{
		"api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
	}

### response

	{
		"success": true,
		"errors": null,
		"result": {
			"id": 58a6b00d4de5a8611522948c,
			"title": "Sla + Crypton Upp", 
			"teamId": context.team[0], 
			"accountId": context.account[0], 
			"pipelineId": context.pipeline[0], 
			"stageId": context.stage[0], 
			"createdById": context.user[0], 
			"status": "New",
			"value": 20, 
			"expectedValue": 20, 
			"summary": summary, 
			"orderNumber": 1, 
			"createdOn": 6345654321, 
			"modifiedOn": 5455456421,
			"closeDate": 56468732131, 
			"deadlineDate": 8979444133, 
			"nextFollowupId": "57d11189eba977777db405fa",
			"customFields": [
				{
					identifier: "transactionsThisMonth",
					value: 20
				}
			], 
		}
	}


## errors

For example, if the id of the deal is not valid, error will be shown as,  

Url - https://app.upp.io/rest/v1/deals/58a6b00d41522948c 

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

The possible errors for this API call are listed below.

|	Errors      				|				Explanation																	|
| ------------------			|------------------------------------------------------												|
| 	Invalid id				|  If the given id is not valid, error will be displayed.       	 										|
| 	Id is required	field		|  To get the details of a deal, id is required. If id is not specified, it results in error      				|
| 	Invalid API KEY			|  If the generated API KEY and the API KEY that is specified don't match, then it results in invalid API KEY	|
