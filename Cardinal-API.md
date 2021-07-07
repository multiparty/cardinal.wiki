## The following API endpoints can be used on a cardinal server

### /api/submit_workflow ###
Submit a workflow to the database.
```json
{                                                                                
    "source_key": "HRIO/workflow/std_dev_HRI0.py",
    "source_bucket": "HRI0",
    "operation": "stv_dev",
    "dataset_id": "HRI0",
    "big_number": true,
    "fixed_point": true,
    "decimal_digits": 2,
    "integer_digits": 2,
    "negative_number": 2,
    "zp: : true                                                                          
}
```  

### /api/submit_dataset ###
Submit a dataset to the database.
```json
{                                                      
    "dataset_id": "HRI0",
    "source_bucket": "HRI0",                           
    "source_key": "HRIO/workflow/std_dev_HRI0.py",     
    "pid": 2,                                          
                                                       
}
```

### /api/start_jiff_server ###
Submit workflow information to start a Jiff Server.
Returns the started Jiff server's IP. 
```json 
{                                                               
    "workflow_name": "test-workflow",                           
    "dataset_id": "HRI107",                                     
    "operation": "std-dev",                                     
    "PID": 1,                                                    
    "other_cardinals": [[2, "23.45.67.89"], [3, "34.56.78.90"]],
    "jiff_server": "45.67.89.01"                                
}                
```

### /api/submit ###
Use to start processing the workflow, uses information submitted from submit_dataset, submit_workflow, and start_jiff_server.
```json
{                                                               
    "workflow_name": "test-workflow",                           
    "dataset_id": "HRI107",                                     
    "operation": "std-dev",                                     
    "PID": 1,                                                    
    "other_cardinals": [[2, "23.45.67.89"], [3, "34.56.78.90"]],
    "jiff_server": "45.67.89.01"                                
}                                                               
```

### /api/submit_ip_address ###
This is internal and deprecated. Cardinal instances now submit directly to the database. 
Posting to this endpoint will still submit a pod to the database, but it should be unnecessary. 
```json
{                                    
    "workflow_name": "test-workflow",
    "from_pid": 2,                   
    "pod_ip_address": "xx.xx.xx.xx"  
}      
```                              
                                                                                                                                                               

