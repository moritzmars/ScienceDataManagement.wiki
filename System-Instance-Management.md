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
import org.jdom2.Document;
import org.jdom2.Element;
import org.jdom2.Namespace;
import org.jdom2.input.SAXBuilder;

public class ElsevierScienceDirectConnectorBufferAbstract implements ICloudPaperConnector {

    private ApplicationConfiguration applicationConfiguration;

    public ElsevierScienceDirectConnectorBufferAbstract(ApplicationConfiguration applicationConfiguration) {
        this.applicationConfiguration = applicationConfiguration;
    }

    int progress = 0;
    int itemTreshhold = 50;

    @Override
    public SearchDefinitonExecution getCloudPapers(SearchDefinition searchDefiniton) throws Exception {
        //IMappingDefinitonManager mappingDefinitonManager = new MappingDefinitonManager(); 
        //List<MappingDefinition> mappingDefinitons = mappingDefinitonManager.getMappingDefinitons(""); 
        SearchDefinitonExecution searchDefinitonExecution = new SearchDefinitonExecution();
...
'
