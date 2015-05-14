The application allows you to define expert search profils. Within an expert search, you are able to define complex queries. 

An expert query can be defined inside the "Create Search Definition" tab on the "Expert Search Query" field textbox: 

![2015-05-14 12_29_33-mozilla firefox](https://cloud.githubusercontent.com/assets/4331201/7630294/02bff65e-fa35-11e4-8fb4-6c21191973f2.png)

Because each database has his own field definition, a mapping between the fields is necessary. Thefore the application supports the so called the "Meta Search Fields" feature. The defined "Meta Search Fields" will be replaced during the execution of query against the system specific field names. 

The "Meta Search Fields" are defined inside the Meta Field Definition site. This site can be opened by clicking on "Meta Field Definition" inside the "Connector Management" tab. 

![2015-05-14 12_36_54-facelet title](https://cloud.githubusercontent.com/assets/4331201/7630413/02502b20-fa36-11e4-9f0a-5692a40aeebb.png)

On this site you can define new "Meta Fields". Therefore just enter the new metafield name in the textbox and click on "Add Meta Search Field". It is recommend to start and end the "Meta Field" name with a special character like for example "%"

![2015-05-14 12_39_44-mozilla firefox](https://cloud.githubusercontent.com/assets/4331201/7630455/678b4aec-fa36-11e4-8459-4158b6312ed3.png)

After you have defined a "Meta Field" you can now assign the "Meta Field" with a specific field name for each connector. Therefore return to the connector site and select a connector. Afterwards click on edit. 

![2015-05-14 12_36_54-facelet title](https://cloud.githubusercontent.com/assets/4331201/7638356/64114dd8-fa74-11e4-8361-e467a32f3f47.png)

Inside the connector edit page, you are able to set the mapping from the "Meta Field" to the system specific fields. Therefore you just select the Meta Field name and enter the corresponding specific field name. The value will be saved by clicking on "Update Mapping".

![2015-05-14 20_05_08-mozilla firefox](https://cloud.githubusercontent.com/assets/4331201/7638399/b27058a2-fa74-11e4-9c91-bca5cc4080a5.png)
