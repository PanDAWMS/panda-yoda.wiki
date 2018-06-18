
[[Installing Yoda]]

## Yoda Overview

Yoda is an MPI-enabled job payload manager for the ATLAS experiment which plugs into the PanDA Event Service model for running work on HPCs under the supervision of the Harvester service. As shown in the figure below, Yoda runs a droid process on each MPI rank which is intended to be mapped one MPI rank to one physical compute node of an HPC.
![Yoda](https://github.com/PanDAWMS/panda-yoda/blob/master/images/yoda.png "Yoda Diagram")
Each Droid is responsible for starting an ATLAS Athena application as described in jobs provided by the primary yoda thread running on Rank 0. Yoda communicates with Harvester to receive work descriptions and then passes that information to droids upon request. Yoda & Droid use MPI to communicate. Droid communicates with AthenaMP using Yampl.

## Yoda Process Description
![Yoda Process](https://github.com/PanDAWMS/panda-yoda/blob/master/images/yoda_process.png "Yoda Process Diagram")
The Yoda process is responsible for communicating with Harvester and responding to requests from Droid processes. Yoda keeps track of work needing to be done. When Droid sends a request for work, Yoda provides it or responds that no work remains. This model ensures that Yoda does not need to keep track of all the droid ranks and what work they are each doing. This reduces the memory overhead and logical complexity.

Yoda is composed of a few subthreads to avoid blocking. These threads all inherit from the [StatefulThread](../blob/master/pandayoda/common/StatefulService.py) class which simple adds some states to the `Threading` python base class.

### MPIService

The [MPIService](../blob/master/pandayoda/common/MPIService.py) thread manages all the MPI communication between Yoda and Droid ranks. This thread receives messages from MPI and sends them to other threads via [SerialQueue](../blob/master/pandayoda/common/SerialQueue.py). It also listens for outgoing MPI messages from other threads on its own [SerialQueue](../blob/master/pandayoda/common/SerialQueue.py) (which is just a python Queue object that handles the json-ization of the messages).

All messages in Yoda are simple dictionary objects. They all have a 'type' defined in [MessageTypes](../blob/master/pandayoda/common/MessageTypes.py). If no type is given, there will be an error or exception.

To ensure only one MPIService is instantiated per MPI rank, one should always use it in a module via

```python
from pandayoda.common import MPIService
myrank = MPIService.mpiService.rank
```

### FileManager
The [FileManager](../blob/master/pandayoda/yoda/FileManager.py) thread listens for incoming messages from the MPIService and communicates output files from AthenaMP instances to Harvester. 

### WorkManager

The [WorkManager](../blob/master/pandayoda/yoda/WorkManager.py) thread manages all the work that Yoda has to give to Droid ranks. When the [WorkManager](../blob/master/pandayoda/yoda/WorkManager.py) is launched it initiates a job request from Harvester. Typically this would require a request for a job from a Droid, but doing this at start up decreases latency.

The [WorkManager](../blob/master/pandayoda/yoda/WorkManager.py) can cache requests received from Droid ranks while other threads, like the [shared_file_messenger](../blob/master/pandayoda/yoda/shared_file_messenger.py), completes requests to Harvester, etc.

Two service threads inside [WorkManager](../blob/master/pandayoda/yoda/WorkManager.py), [RequestHarvesterJob](../blob/master/pandayoda/yoda/RequestHarvesterJob.py) & [RequestHarvesterEventRanges](../blob/master/pandayoda/yoda/RequestHarvesterEventRanges.py), are triggered at the start of the [WorkManager](../blob/master/pandayoda/yoda/WorkManager.py) and whenever a Droid request for more jobs or more event ranges is sent. These service threads use the `messenger_plugin_module,` specified in the configuration, to communicate with Harvester to retrieve work. Currently only the [shared_file_messenger](../blob/master/pandayoda/yoda/shared_file_messenger.py) is supported, however, we expect to develop a socket based messenger in the future.

[RequestHarvesterEventRanges](../blob/master/pandayoda/yoda/RequestHarvesterEventRanges.py) has some additional functionality to improve efficiency. This thread will set its `NO_MORE_EVENT_RANGES` flag which will then trigger Yoda/Droids to shut down after current event ranges are completely processed. This happens in two cases, if a request for event ranges is made and Harvester provides an empty response or if a response is not received within the time out set by `RequestHarvesterEventRanges.eventrange_timeout`. An empty response from Harvester constitutes a file with a dictionary that has an entry for the current Panda Job ID, but the event range list is empty.

## Droid Process Description
![Droid Process](https://github.com/PanDAWMS/panda-yoda/blob/master/images/droid_process.png "Droid Process Diagram")
The [Droid](../blob/master/pandayoda/droid/Droid.py) process runs on each node of the HPC and launches the actual Athena payload. [Droid](../blob/master/pandayoda/droid/Droid.py) initiates a Job request to Yoda when it first begins. The job description will be provided to both the [TransformManager](../blob/master/pandayoda/droid/TransformManager.py) and the [JobComm](../blob/master/pandayoda/droid/JobComm.py). 

### TransformManager
The [TransformManager](../blob/master/pandayoda/droid/TransformManager.py) is responsible for launching the Athena payload as a subprocess and monitoring its status. The [TransformManager](../blob/master/pandayoda/droid/TransformManager.py) first waits a job description which defines the payload specifics, input files, etc. If the payload exits, this thread exits. The [TransformManager](../blob/master/pandayoda/droid/TransformManager.py) creates the bash script which is run in a python `subprocess.Popen` call. 

The bash script may be run inside a container using the `TransformManager.container_prefix` setting in the configure file. This command will be prepended to the bash script. Make sure `TransformManager.use_container` is set to `true` to use this.

The `TransformManager.ATHENA_PROC_NUMBER` setting in the config file will set the number of AthenaMP workers to use.

### JobComm

The [JobComm](../blob/master/pandayoda/droid/JobComm.py) communicates with the running AthenaMP workers via the [python-yampl](https://github.com/vitillo/python-yampl) interface. It listens on the yampl socket for incoming messages from Athena and responds as needed. When an AthenaMP worker provides output file information, that information is forwarded to Yoda which is in turn relayed to Harvester. AthenaMP requests new Event Ranges and [JobComm](../blob/master/pandayoda/droid/JobComm.py) provides them when available.
