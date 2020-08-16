# Purpose:

Nodesearch is a node.js application interfacing with Elasticsearch. It provides only the API part of the application - neither the front-end ( CSS/Javascript ) nor the database part ( Elastic Search ).

It provides the following functionalities:
- search using a keyword
- filtering
- grouping results in categories and giving the count of each category for the text searched
- caching queries
- flushing the cache
- paging

# API specification:

## Root path:
**/**_elasticsearchindexname_**/**_elasticsearchcollectionname_**/search/**

## Parameters: 
* term: term or phrase you are looking for.
* category: category used for filtering. In the current version of this application, you can use only one category.
* subCategory: sub category used for filtering. In the current version of this application, you can select only one subcategory.
* offset: get results starting from the given document number ( first document is 0 ).
* pageSize: number of documents returned by one API call.

# Configuration:

## config/config_common.json
Configurations common to all environments ( dev + production )

Example:

`{`
    `"source":"json",`
    `"port":"8000",`
    `"proximity":"10",`
    `"queryBuildingParameters":`
    `{`
        `"allowedQueryParameters":["category","subCategory"],`
        `"pagingParameters":{`
            `"offset":"",`
            `"pageSize":""`
        `},`
        `"columnParameters":["question","answer"],`
        `"aggregations":["category"],`
        `"subAggregations":["subCategory"]`
    `},`
    `"cacheConfiguration":`
    `{`
        `"stdTTL":0,`
        `"checkperiod":0,`
        `"useClones":true,`
        `"deleteOnExpire":true,`
        `"enableLegacyCallbacks":false,`
        `"maxKeys":-1`
    `}`
`}`

Meaning of the parameters : 

    `"proximity":"10",`
    `"queryBuildingParameters":`
    `{`
        `"allowedQueryParameters":["category","subCategory"],` 
        `"pagingParameters":{`
            `"offset":"",`
            `"pageSize":""`
        `},`
        `"columnParameters":["question","answer"],`
        `"aggregations":["category"],`
        `"subAggregations":["subCategory"]`
    `},`

## config/config_development.json
Configurations related to development only

Example:
`{`
  `"elastic":{`
    `"host": "localhost",`
    `"port":"9200"`
  `},`
  `"sslOptions":{`
    `"key": "C:\\mykeydirectory\\me.com.key",`
    `"ca":"",`
    `"cert": "C:\\mykeydirectory\\me.com.crt"`
  `}`

`}`

## config/config_production.json
Configurations related to production only. This file has the same parameters as config_development.json but the values of course are specific to production ( for example the path of the certificate and private keys ).


# Log files:

Log files are located in the log directory

