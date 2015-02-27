Define, edit or delete data export instanes inside the data export management tab. 

### Create new data export instance. 

1. Click on the Create New Data Export Instance button. 
![2015-02-27 15_09_56-facelet title](https://cloud.githubusercontent.com/assets/4331201/6413747/bc934dda-be92-11e4-9fdc-cf82ad0854f4.png)
1. On the new data export instance site, enter a name and the data export instance code and click afterwards on save.  
![2015-02-27 15_10_47-mozilla firefox](https://cloud.githubusercontent.com/assets/4331201/6413760/d8b0f954-be92-11e4-884b-400f1b19d743.png)

* **_Name:_** Name of the data export instance. 
* **_Groovy Code:_** Groovy Code of the data export instance. The code must implement the  IExportScientificPaperMetaInformation. 
Example code (only fist part): 

'
...
public class ExcelDataExport implements IExportScientificPaperMetaInformation {
    @Override
    public void export(Map<String, List<Object>> dataToExport, OutputStream outputStream) throws Exception {
...
'
### Edit new data export instance. 

2. Select a defined data export instance and click on Edit Data Export Definition. 
![2015-02-27 15_12_19-facelet title](https://cloud.githubusercontent.com/assets/4331201/6413795/10859eca-be93-11e4-9b74-f3adcaaae5b3.png)
2. You can now change the data export definition. Click on safe to safe your changes. 
![2015-02-27 15_13_03-mozilla firefox](https://cloud.githubusercontent.com/assets/4331201/6413806/282a8fc2-be93-11e4-99e9-f65820a21bb6.png)
* **_Name:_** Name of the data export instance. 
* **_Groovy Code:_** Groovy Code of the data export instance. The code must implement the IExportScientificPaperMetaInformation interace. 
### Delete data export instance. 

3. Select the data export instance, which you want to delete and click Delete Data Export Instance. The data export instane will immediately be deleted. Attention: The deletion will immedidately executed without any approval dialog. 
![2015-02-27 15_14_13-facelet title](https://cloud.githubusercontent.com/assets/4331201/6413833/69b2ef02-be93-11e4-8422-6d5a1a8ee23f.png)


