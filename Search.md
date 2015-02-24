Inside the search tab you can execute defined search queries. If you have not defined a search query, please define one at the [Search Definition](Search Definition) section. 

### Run a search query

1. Please select a search query.  After you have select a search definition, the application loads all associated system instances and in case you have already crawled using this search definiton, all last results will be displayed. 
![2015-02-24 20_56_40-facelet title](https://cloud.githubusercontent.com/assets/4331201/6357858/b78aba80-bc67-11e4-82b4-f6544d356aeb.png)
2. After you have select a search query, you can start the crawl by clicking on the "Start Search" button. The duration of the crawl depends an several factors and can take several minutes. The progress bar displays the current progress. 
![2015-02-24 23_06_23-facelet title](https://cloud.githubusercontent.com/assets/4331201/6360385/df0b008a-bc79-11e4-9e22-f75292deb4cb.png)

### View last search results


1. Please select a search query.  After you have select a search definition, the application loads all associated system instances and all data from the last crawl. 
![2015-02-24 23_11_24-facelet title](https://cloud.githubusercontent.com/assets/4331201/6360483/8e051788-bc7a-11e4-858b-a352e4923d04.png)

**Overview system instances:**

* **_Total Items:_** All items, which are found by the search definition query. 
* **_Crawled Items:_** Items which are parsed and managed by the connector. 
* **_New Items Found:_** Items, which did not exists on the the local database. The connector will safe these items. 
* **_Local Items:_** Items, which are already safed to the local database. The connector will skip these items. 
* **_Query:_** Executed query
* **_Request Url:_** URL of the web service.
* **_Start time:_** Start time of the crawl. 
* **_Finished time:_** Finished time of the crawl. 
* **_System instance name:_** Name of the system instance, to which the execution info belongs. 
* **_Search state:_** Display the state of the crawl. In case of an error the state is "Failure" otherwise it is Success. 
* **_Message:_** Empty on search state "Success". On search state "Failure" the exception stack trace is displayed. 