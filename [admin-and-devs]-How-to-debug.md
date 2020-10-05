## Debugging pipeline code
### Imports
Import the packages and scripts required to execute the code that you're debugging. The simplest solution is to execute the imports located at the top of the page. E.g., in behavior_ingest (you don't necessarily have to load all those, it's just easier):   

		import datajoint as dj
		import logging
		from datetime import datetime

		from pipeline import lab, experiment
		from pipeline import get_schema_name

		from pipeline.ingest import session_ingest, get_loader

		schema = dj.schema(get_schema_name('ingestion'))

		log = logging.getLogger(__name__)
		log.setLevel(logging.DEBUG)


		loader = get_loader()

If you're working on a loader script, it helps to have it loaded too.  
For example   

		from pipeline.ingest.loaders.vincent import VincentLoader
		self = VincentLoader('Z:/Vincent/Ephys/', dj.config)

### Keys
Insertion and retrieval of data in the pipeline makes use of keys.   
Defining a key lets you test your code for a particular entry. E.g.:   
`key= {'subject_id': 'vIRt49', 'session': 4}`   
In this example, `subject_id` and `session` are fields in the Session schema (defined in experiment.py).   
To take a look at those fields and write other keys as needed, check the schema's code directly, and import the schema and call it:   

		```
		from pipeline import experiment
		experiment.Session()
		Out[11]: 
		*subject_id    *session    session_date   session_time   session_basena username     rig           
		+------------+ +---------+ +------------+ +------------+ +------------+ +----------+ +------------+
		```

This key is then used as a filter to constraint retrieval/insertion calls. For example:   
`session_dir = (session_ingest.InsertedSession & key).fetch1('sess_data_dir')`   
`session_basename = (experiment.Session & key).fetch1('session_basename')`   


## Managing job reservations and errors 
### errors
Datajoint has a built-in job reservation process described here: (https://docs.datajoint.io/python/computation/05-distributed-computing.html). Every schema has a jobs table. For example, call `behavior_ingest.schema.jobs`.   

If some error occurs during the data ingestion, record of it will be kept in the error log, and that specific bit of data will be skipped at the next ingestion.  To list the errors, you can print them:   
`print(behavior_ingest.schema.jobs.fetch('error_stack')[-1])`   
Or load them in a variable and display particular errors:   
`error_stacks = behavior_ingest.schema.jobs.fetch('error_stack')`   
`error_stack[0]`   

To delete all job records, and thus allow ingestion of the previously faulty data, run:   
`behavior_ingest.schema.jobs.delete()`   

### Deleting data
When debugging import functions, you may need to delete data that was previously imported.   
To do so, delete the sessions under consideration. Load the ingest schema, and the experiment schema, then delete records:   

		from pipeline import experiment
		from pipeline.ingest import session_ingest, tracking_ingest, ephys_ingest, behavior_ingest
		experiment.Session.delete()

Unless you want to delete all records, it is advisable to restrict that call with a key. E.g.:   
`(experiment.Session & {'subject_id': 'vIRt49', 'session': 4}).delete()`   

You can also target data deletion to a specific schema in a similar fashion:   
`(ephys.ProbeInsertion & {'subject_id': 'vIRt49', 'session': '1'}).delete()`   

