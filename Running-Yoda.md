Yoda's command line args:
* `-c`,`--yoda-config`: The Yoda Config file is where most configuration information is set.
* `-w`,`--working-path`: The Directory in which to run yoda_droid.
* `-t`',`--wall-clock-limit`: The wall clock time limit in minutes. If given, yoda will trigger all droid ranks to kill their subprocesses and exit. Then Yoda will perform log/output file cleanup.
* `--debug`: Set Logger to DEBUG
* `--error`: Set Logger to ERROR
* `--warning`:Set Logger to ERROR
* `--test-without-harvester`: For testing purposes. If running without harvester. This flag will turn on some behaviors to correct for the fact that Harvester is not present. Not fully functional as of yet. No promises here.