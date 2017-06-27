
[[Installing Yoda]]

## Yoda Overview

Yoda is an MPI-enabled job payload manager for the ATLAS experiment which plugs into the PanDA Event Service model for running work on HPCs under the supervision of the Harvester service. As shown in the figure below, Yoda runs a droid process on each MPI rank which is intended to be mapped one MPI rank to one physical compute node of an HPC.
![Yoda](https://github.com/PanDAWMS/panda-yoda/blob/master/images/yoda.png "Yoda Diagram")
Each Droid is responsible for starting an ATLAS Athena application as described in jobs provided by the primary yoda thread running on Rank 0. Yoda communicates with Harvester to receive work descriptions and then passes that information to droids upon request. Yoda & Droid use MPI to communicate. Droid communicates with AthenaMP using Yampl.

## Yoda Process Description
![Yoda Process](https://github.com/PanDAWMS/panda-yoda/blob/master/images/yoda_proc.png "Yoda Process Diagram")

## Droid Process Description
![Droid Process](https://github.com/PanDAWMS/panda-yoda/blob/master/images/droid_proc.png "Droid Process Diagram")