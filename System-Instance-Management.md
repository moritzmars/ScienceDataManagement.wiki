Define, edit or delete system instances inside the system instance management tab. 

### Create new system instance. 

1. Click on the Create New System instance button. 
![2015-02-27 11_36_50-facelet title](https://cloud.githubusercontent.com/assets/4331201/6411073/06b5ff98-be75-11e4-8590-569b67f79acc.png)
1. On the new system instance side enter a name and the system instance code and click afterwards on save.  
![2015-02-27 11_38_58-mozilla firefox](https://cloud.githubusercontent.com/assets/4331201/6411090/3f90e472-be75-11e4-8616-0fbb9520fc2c.png)

* **_Name:_** Name of the system instance. 
* **_Groovy Code:_** Groovy Code of the system instance. The code must implement the ICloudPaperConnector interace. 
Example code (only fist part): 

'
...
public class ElsevierScienceDirectConnectorBufferAbstract implements ICloudPaperConnector 
...
    @Override
    public SearchDefinitonExecution getCloudPapers(SearchDefinition searchDefiniton) throws Exception 
...
'
### Edit new system instance. 

2. Select a defined definition and click on Edit Search Definition. 
![2015-02-27 11_45_33-facelet title](https://cloud.githubusercontent.com/assets/4331201/6411154/2bcc5c4a-be76-11e4-996a-91942eef15ba.png)
2. You can now change the search definition. Click on safe to safe your changes. 
![2015-02-27 11_46_10-mozilla firefox](https://cloud.githubusercontent.com/assets/4331201/6411193/7aaea9c6-be76-11e4-81dc-1c01a013f42a.png)
* **_Name:_** Name of the system instance. 
* **_Groovy Code:_** Groovy Code of the system instance. The code must implement the ICloudPaperConnector interace. 
### Delete system instance. 

3. Select the system instance, which you want to delete and click Delete System Instance. The system instane will immediately be deleted. Attention: The deletion will immedidately executed without any approval dialog. 
![2015-02-27 15_06_29-facelet title](https://cloud.githubusercontent.com/assets/4331201/6413678/50dd235e-be92-11e4-8de5-a80be0a2cdf9.png)


