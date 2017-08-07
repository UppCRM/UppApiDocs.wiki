# get Deals

**Url** - https://app.upp.io/rest/v1/deal  

**Method** - GET  

## parameters

| Attributes        | Type         		| Value 					|	Description					| Required		|
| ------------------|--------------		| -------------------------	|----------------------------			|-------------		|
| id		          | id      			|	58a6b00d4de5a8611522948c	| Deal id        					|	Optional		|
| title  			| string  			|	Sla + Crypton Upp 		| Deal title						|	Yes - unique	|
| accountId		| id       			|    context.user[0]		| Account id of deal				|	Optional		|
| pipelineId		| id       			|    545454				| Pipeline id of deal				|	Optional		|
| stageId			| id 				|    5645546				| Stage id of deal					|	Optional		|
| createdById	     | id       			|    4587					| Deal created by					|	Yes - unique	|
| status	     	| string       		|    New					| Status of deal					|	Optional		|
| value	     	| float       			|	50.20				| Deal value						|	Optional		|
| expectedValue	| float       			|	52.30				| Expected value of deal				|	Optional		|
| orderNumber	     | number       		|    05					| Order number of deal				|	Optional		|
| summary	     	| string       		|	summary1				| summary of deal					|	Optional		|
| closeDate	     | date       			|	465432112				| Close date of deal				|	Optional		|
| nextFollowupId	| id       			|	452					| Follow up id of deal				|	Optional		|

## description

This API call returns the list of all deals. 

## example

Url - https://app.upp.io/rest/v1/deal

### response

	{
		"success":true,
		"errors":null,
		"result":{
			"data":[{
				"id": 58a6b00d4de5a8611522948c,
				"title": "Crypton Upp", 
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
				"createdOn": 741258, 
				"modifiedOn": 963258,
				"closeDate": 852147, 
				"deadlineDate": 852369, 
				"nextFollowupId": "57d11189eba977777db405fa",
				"customFields": [
					{
						"identifier": "transactionsThisMonth",
						"value": 20
					}
				],
			},{
				"id": 58a6b00d4de5a8611522948e,
				"title": "Crypton Upp", 
				"teamId": context.team[1], 
				"accountId": context.account[1], 
				"pipelineId": context.pipeline[1], 
				"stageId": context.stage[1], 
				"createdById": context.user[1], 
				"status": "New",
				"value": 25, 
				"expectedValue": 25, 
				"summary": summary1, 
				"orderNumber": 2, 
				"createdOn": 123654, 
				"modifiedOn": 145236,
				"closeDate": 785496, 
				"deadlineDate": 456987, 
				"nextFollowupId": "57d11189eba977777db405fa",
				"customFields": [
					{
						"identifier": "transactionsThisMonth",
						"value": 20
					}
				],
			}],
			"total":2,
			"limit":0,
			"skip":0
		}
	}

## errors

For example, if API KEY is not valid, error will be shown as, 

Url - https://app.upp.io/rest/v1/deals/ 

### request

	//header
	{
		"api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
	}

### response

	{
		"result": "",
		"errors": [
			"Invalid API KEY" 
		]
		"success": 0
	}

## error Messages

The possible errors for this API call is listed below.

|	Errors      				|				Explanation																	|
| ------------------			|------------------------------------------------------												|
| 	Invalid API KEY			|  If the generated API KEY and the API KEY that is specified don't match, then it results in invalid API KEY	|


