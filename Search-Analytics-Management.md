The search analytics management allows you to analyse executed search queries. You can define new analytics queries, update or delete existings ones. You can easily export the analytiv results.

### Define new search anayltic

1. Click on the button "New Search Analytic". The new search analytiv interface will open.
![2015-02-27 11_01_56-mozilla firefox](https://cloud.githubusercontent.com/assets/4331201/6410506/3389ec50-be70-11e4-9953-8029f0a61c72.png)
1. Please define a new search analytiv: 

* **_Name:_** Name of the search analytic. 
* **_Query:_** Query of the search analytic. You can query all databases of the application. For more information about the internal structure please hava a look at the ????????????? section. 

Example analytic: 

`SELECT Count(*) As PublishCount, GivenName, SurName FROM sciencedatamanagement.scientific_paper_meta_information as A  inner join scientific_paper_meta_information_authors B on A.ID= B.Scientific_Paper_Meta_Information_ID inner join search_definiton_execution C on C.ID= A.Search_Definiton_Execution_ID inner join search_definition_execution_run D on D.ID= C.search_definition_execution_run_ID  where C.search_definition_execution_run_ID = %s Group By(SurName) order by PublishCount DESC;`


### Edit existing search anayltic

2. Select a search analytic and click on Edit Search Analytic.
![2015-02-27 11_14_32-facelet title](https://cloud.githubusercontent.com/assets/4331201/6410722/de8f793e-be71-11e4-88bb-aad9bc860086.png)
2. The search analytiv informations will be loaded. You can now change the definition. 
![2015-02-27 11_16_38-mozilla firefox](https://cloud.githubusercontent.com/assets/4331201/6410748/2402266a-be72-11e4-9511-5ff6106fba48.png)
* **_Name:_** Name of the search analytic. 
* **_Query:_** Query of the search analytic. You can query all databases of the application. For more information about the internal structure please hava a look at the ????????????? section. 
2. To save the changes please click on save.

### Delete a search analytic. 
3. Please select a already defined search analytic and click afterwards on Delete Search Analytic. The search analytic will now be deleted. Attention: The deletion will immedidately executed without any approval. 

### Execute search analytic. 

4. Please select a search definition. 
![2015-02-27 11_21_39-facelet title](https://cloud.githubusercontent.com/assets/4331201/6410834/d5817b48-be72-11e4-9de5-cf5d71bbc38d.png)
4. Please select a search definition execution. 
![2015-02-27 11_22_39-facelet title](https://cloud.githubusercontent.com/assets/4331201/6410853/fc01cf7a-be72-11e4-98ab-52f6660c3549.png)
4. Please select a search analytic. 
![2015-02-27 11_23_43-facelet title](https://cloud.githubusercontent.com/assets/4331201/6410870/1ff1129c-be73-11e4-8914-af8fdcd4a50a.png)
4. After the selection the results of the analytic will be loaded. 
![2015-02-27 11_25_07-facelet title](https://cloud.githubusercontent.com/assets/4331201/6410902/513481fe-be73-11e4-8b92-822372697289.png)

### Expart a search analytic. 

5. Please execute a search analytiv. The analytics result will be loaded. 
5. You can now export by selecting an export modul and click on Export. 
![2015-02-27 11_26_36-facelet title](https://cloud.githubusercontent.com/assets/4331201/6410912/85d9db0c-be73-11e4-8292-a55f48f0dfe2.png)