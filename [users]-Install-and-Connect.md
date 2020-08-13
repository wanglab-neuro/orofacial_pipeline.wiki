### Installation

* Clone the repository: https://github.com/wanglab-neuro/orofacial_pipeline

* [optional but recommended] create **Python 3** environment  
   * Install [Anaconda](https://www.anaconda.com/products/individual)  
   * [Create environment]( https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html), from the command line (`conda create -n myenv python=3`) or in Anaconda Navigator. 

* For [ERD drawing](https://docs.datajoint.io/python/definition/11-ERD.html) support (on Windows): see [documentation](https://docs.datajoint.io/python/setup/02-DataJoint-Python-Windows-Install-Guide.html).
Install [Graphviz for Windows](https://ci.appveyor.com/project/ellson/graphviz-pl238) and ensure it is in PATH ([64 bit builds tested](https://ci.appveyor.com/api/buildjobs/hlkclpfhf6gnakjq/artifacts/build%2FGraphviz-install.exe)); 

  Then install **pydotplus** : `pip install pydotplus`

* Navigate to the pipeline repository and install it:  
  For standard users: `pip install .` .   
  For developers: `pip install -e .`.  
  To upgrade: update the repository then run `pip install . --upgrade`  

[Note that installing the pipeline will install datajoint and all its dependencies. This can also be done manually:  
   * install **datajoint**: `pip3 install datajoint`  
   * install requirements: `conda install scipy h5py pandas seaborn matplotlib pillow tqdm xlrd numpy jupyter`  ]

### Settings
* Ask the database admin to create a new [user account](https://github.com/wanglab-neuro/orofacial_pipeline/wiki/%5Badmin%5D-Install-the-pipeline-on-a-local-database) for you. 

* Create a **dj_local_conf.json** file at the pipeline's root directory (see the example file provided)

* Change the config settings in the json file, manually, or [using dj.config](https://docs.datajoint.io/python/setup/01-Install-and-Connect.html#other-configuration-settings).

* Open python console (e.g., ipython) and import datajoint with `import datajoint as dj`

   when `dj_local_conf.json` file exists, the command `dj.config` will return configuration, such as 

```   {   'connection.charset': '',
       'connection.init_function': None,
       'custom': {   'data_root_dir': 'D:/Vincent/',
                     'database.prefix': 'cosmo_',
                     'rig': 'vincent_ephys_335',
                     'session_loader_class': 'VincentLoader',
                     'username': 'vincent'},
       'database.host': '10.122.999.999',  
       'database.password': 'pwd',
       'database.port': 3306,
       'database.reconnect': True,
       'database.use_tls': None,
       'database.user': 'user',
       'display.limit': 7,
       'display.show_tuple_count': True,
       'display.width': 14,
       'enable_python_native_blobs': True,
       'fetch_format': 'array',
       'loglevel': 'INFO',
       'safemode': True,
       'stores': {}}
