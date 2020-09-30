## How to load data into the pipeline

To populate the database with your data, you will use ingestion scripts (these are located in the Ingest folder) and a loader. Only the loader needs to be customized. If your data structure and file formats are compatible with another user's loader, then you're good to go! Otherwise, you'll need to write your loader (see below) 

#### Ingestion scripts

There are four ingestion scripts, each performing a specific task: 
*session_ingest* will identify the files associated with each recording sessions. A session corresponds to a set of files recorded simultaneously, such as an ephys recording and a video file. The data typically require some preprocessing before ingestion (e.g., spike sorting, whisker tracking). 
*behavior_ingest* will load data related to the trial structure, task conditions, behavior performance, TTLs and so on.  
*tracking_ingest* will load data extracted from video recording (e.g. whisker tracking), actuators (e.g., panel position) or other analog measurments (e.g., air flow sensor). 
*ephys_ingest* will load data derived from electrophysiological recordings. 

These ingestion scripts do not care about file formats and how those are organized. They delegate that task to the loader. Each of them call the loader and expect to receive specific information from it:

*session_ingest*  
        + subject_name
        + session_date
        + session_time
        + session_basename
        + session_files
        + username
        + rig

*behavior_ingest*
        + Task
        + Photostim       return all info available
            + PhotostimLocation Location can be provided later
        + SessionTrial
        + PhotostimTrial
        + PhotostimEvent
        + Project

*tracking_ingest*

*ephys_ingest*
        + ProbeInsertion
            + lab.Probe
            + lab.ElectrodeConfig
        + ProbeInsertion.RecordingSystemSetup
        + LFP and LFP.Channel (if applicable)
        + Clustering
        + Unit and Unit.Waveform
        + PhotoTaggedUnit (if applicable)

#### Loader



