
[[Installing Yoda]]

## Yoda Overview

Yoda is an MPI-enabled job payload manager for the ATLAS experiment which plugs into the PanDA Event Service model for running work on HPCs under the supervision of the Harvester service. As shown in the figure below, Yoda runs a droid process on each MPI rank which is intended to be mapped one MPI rank to one physical compute node of an HPC.
![Yoda](https://github.com/PanDAWMS/panda-yoda/blob/master/images/yoda.png "Yoda Diagram")
Each Droid is responsible for starting an ATLAS Athena application as described in jobs provided by the primary yoda thread running on Rank 0. Yoda communicates with Harvester to receive work descriptions and then passes that information to droids upon request. Yoda & Droid use MPI to communicate. Droid communicates with AthenaMP using Yampl.

## Yoda Process Description
![Yoda Process](https://github.com/PanDAWMS/panda-yoda/blob/master/images/yoda_process.png "Yoda Process Diagram")
The Yoda process is responsible for communicating with Harvester and responding to requests from Droid processes. Yoda keeps track of work needs to be done and when droid sends a request for work, Yoda provides it or responds that no work remains. This model ensures that Yoda does not need to keep track of all the droid ranks and what work they are each doing. This reduces the memory overhead.

The Work Manager thread manages all the work that Yoda has to give to Droid processes.

Two service threads, GetJob & GetEventRange, are triggered at the start of the Work Manager and whenever a droid request for more jobs or more event ranges is sent. These service threads use the `messenger_plugin_module` specified in the configuration to communicate with Harvester to retrieve work.

The Work Manager keeps a list of on going DroidRequests which are threads handling MPI requests from the droids. The Work Manager always makes sure one Droid Request is in the listening state so that MPI requests are received quickly and not blocked.

## Droid Process Description
![Droid Process](https://github.com/PanDAWMS/panda-yoda/blob/master/images/droid_process.png "Droid Process Diagram")
The Droid process runs on each node of the HPC and launches the actual Athena payload. The Job Manager is responsible for launching the Athena payload as a subprocess and monitoring its status. The Job Manager first requests a job description which defines the payload specifics, input files, etc. If the payload exists, it requests another job description.

The Job Comm communicates with the running AthenaMP workers via the yampl interface. It provides event ranges when requested and also requests event ranges from Yoda when needed. When AthenaMP ranks provide output file information, that information is forwarded to the File Manager for stage-out.

The File Manager stages-out event service files from AthenaMP workers.

## File organization

