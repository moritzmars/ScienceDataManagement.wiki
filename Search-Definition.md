Inside the search definition you can define new search definition, edit or delete existing ones. 

### Define new search definition

1. Click on the button "New Search Definition". The new search definition interface will open. 
![2015-02-26 11_C18_17-facelet title](https://cloud.githubusercontent.com/assets/4331201/6390026/35f70aee-bda9-11e4-9f1a-de5b97368b68.png)
2. Set the following informations of the search definition. 

* **_Name:_** Display name of the search definition (example: cancer and medical query)
* **_System Instanes:_** Add all system instance, which should be used during crawl with this search definition. 
* **_Search query:_** Define a search query. You can add search terms (example: cancer) by clicking on add. Concatenate the terms with operations. Delete existing search terms by clicking on delete. 
![2015-02-26 11_24_00-mozilla firefox](https://cloud.githubusercontent.com/assets/4331201/6390132/ff0d60d6-bda9-11e4-955f-ba5bfafa18c8.png)
3. Click on save to create the search definition. 

### Edit existing search definition

1. Please select a already defined search query and click afterwards on Edit Search Definitions. The edit page for the search definition will be loaded. 
![2015-02-26 11_25_45-facelet title](https://cloud.githubusercontent.com/assets/4331201/6390157/3f888ad2-bdaa-11e4-81d1-656619be3bae.png)
2. You can now change the defined search query. 

* **_Name:_** Display name of the search definition (example: cancer and medical query)
* **_System Instanes:_** Add all system instance, which should be used during crawl with this search definition. 
* **vSearch query:_** Define a search query. You can add search terms (example: cancer) by clicking on add. Concatenate the terms with operations. Delete existing search terms by clicking on delete. 
![2015-02-26 11_24_00-mozilla firefox](https://cloud.githubusercontent.com/assets/4331201/6390132/ff0d60d6-bda9-11e4-955f-ba5bfafa18c8.png)
3. Click on save to save the changes. 

### Delete existing search definition

1. Please select a already defined search query and click afterwards on Delete Search Definitions. The search definition will now be deleted. Attention: The deletion will immedidately executed without any approval. 
![2015-02-26 11_43_28-facelet title](https://cloud.githubusercontent.com/assets/4331201/6390442/bed70a14-bdac-11e4-99b1-986829a55f71.png)

### View search definition stats

1. Please select a already defined search query. All executed search definition will be loaded and displayed. 
![2015-02-26 11_45_40-facelet title](https://cloud.githubusercontent.com/assets/4331201/6390482/0a673882-bdad-11e4-9bf7-721d5daf9806.png)

* **_Search Term and Operation:_** The search term and operation of the search definition. 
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