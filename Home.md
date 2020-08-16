# Purpose:

Nodesearch is a node.js application interfacing with Elasticsearch. It provides only the API part of the application - neither the front-end ( CSS/Javascript ) nor the database part ( Elastic Search ).

It provides the following functionalities:
- search using a keyword
- filtering
- in case of more than one keyword entered, priority given to entries where the keywords are the nearest from each other ( proximity is configurable ).
- grouping results in categories and giving the count of each category for the text searched
- highlighting the searched terms in the results
- caching queries
- flushing the cache
- paging

The following functionalities are depending on the configuration of the Elastic search database ( not in scope of the API part ):
- indexation of content
- synonyms
- stemming

# API specification:

## Root path:
**/**_elasticsearchindexname_**/**_elasticsearchcollectionname_**/search/**

## Parameters: 
* term: term or phrase you are looking for.
* category (the name of this parameter can be changed in the configuration, see allowedQueryParameters) : category used for filtering. In the current version of this application, you can use only one category.
* subCategory (the name of this parameter can be changed in the configuration, see allowedQueryParameters): sub category used for filtering. In the current version of this application, you can select only one subcategory.
* offset (default is 0): get results starting from the given document number ( first document is 0 ). 
* pageSize (default is 6): number of documents returned by one API call.

## About the elastic search database that you need to create

For each field that you create, create a field with the same value and which name has the suffix -NGRAM. For example, if you are 

## Output format:
The format of the output follows the format of an elastic search query output, but shows only the information that is useful for a front end application to display the results.

Example of output:
`{"items":[{"id":"https___www_vincent_luciani_com_sitemap_xml_48","category":"SQL","subCategory":"User Administration","question":"Create a user on the same server as you","answer":"CREATE USER 'userlogin'@'localhost' IDENTIFIED BY 'helloThisIsMyPassword!'","highlight":{"question":["<em>Create</em> a <em>user</em> on the same server as you"],"answer":["CREATE <em>USER</em> 'userlogin'@'localhost' IDENTIFIED BY 'helloThisIsMyPassword!'"]}}],"details":{"totalHits":11,"aggregations":{"category":{"doc_count_error_upper_bound":0,"sum_other_doc_count":0,"buckets":[{"key":"SQL","doc_count":9,"subCategory":{"doc_count_error_upper_bound":0,"sum_other_doc_count":0,"buckets":[{"key":"User Administration","doc_count":5},{"key":"Indexes, Keys","doc_count":3},{"key":"Create and Modify Tables","doc_count":1}]}},{"key":"PHP","doc_count":2,"subCategory":{"doc_count_error_upper_bound":0,"sum_other_doc_count":0,"buckets":[{"key":"Deal with files","doc_count":1},{"key":"Error handling","doc_count":1}]}}]}}}}`

## Prerequisites
* Elasticsearch database installed, up and running.
* Data indexed
* Application configured as defined in this wiki
* valid certificate and private key for the domain you are going to use. 
* you have configured an Apache or a Nginx server so that a URL is pointing to the IP of the server on which this application is installed, and to the port indicated in the application configuration ( see explanations below ).

# Configuration:

## config/config_common.json
Configurations common to all environments ( dev + production )

Example:

`{`
    `"source":"json",`
    `"port":"8000",` --- port on which the application is listening
    `"proximity":"10",` --- if proximity is 10, then if two terms are 10 characters or less away from each other in a document, this document's ranking is boosted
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
        `"allowedQueryParameters":["category","subCategory"],` --- Fields in the collection that we are using for filtering
        `"pagingParameters":{`
            `"offset":"",`
            `"pageSize":""`
        `},`
        `"columnParameters":["question","answer"],` --- Fields in the collection where we are looking for the term entered by the user, and also fields we are displaying
        `"aggregations":["category"],`   ---- List of categories used for aggregations ( currently only one supported )
        `"subAggregations":["subCategory"]` --- List of subcategories used for aggregations ( currently only one supported )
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

Log files are located in the log directory. In the case the environment is "production", the log level is "error". In the case the environment is "development", the log level is "debug".
Debug messages are in log/debug.log and error messages are in exceptions.log.



