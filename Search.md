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

**Data:**

* **_ID:_** Internal ID of the paper. 
* **_Title:_** Title of the paper. 
* **_DOI:_** Document Identifier of the paper. 
* **_Url 1:_** URL to the paper. URL is set by the connector. 
* **_Abstract text:_** Abstract of the paper. 
* **_Publication name:_** 
* **_Issue name:_** Name of the issue on which the paperwas published. 
* **_Publish date:_** Date on which the paperwas published.
* **_Volume:_** Volume of the paper. 
* **_Start Page:_** Start page of the paper. 
* **_Issue identifier:_** Identifier of the issue. 
* **_Authors:_** Authors of the paper. 
* **_Affiliates Names:_** Affiliates of the paper. 
* **_Affiliates Countries:_** Affiliates countries of the paper. 
* **_Saved on local db:_** Date on which the paper was saved to local db.

### Export last search result


1. Please select an export modul and click afterwards on Export. 
![2015-02-24 23_51_31-facelet title](https://cloud.githubusercontent.com/assets/4331201/6361174/216d7ac4-bc80-11e4-83f1-f99c65578523.png)
2. Afterwards the browser specific download dialog will let you get the file. 
![2015-02-24 23_52_14-facelet title](https://cloud.githubusercontent.com/assets/4331201/6361185/3d25b952-bc80-11e4-9174-56400e86bd67.png)