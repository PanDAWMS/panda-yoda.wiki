# Yoda Configuration

The `pandayoda/yoda.cfg` file must be configured for your local system. There are separate "configuration blocks" for each python module, e.g. `[yoda_droid]`, `[Yoda]`, `[WorkManager]`, etc.

* `loop_timeout`: Each configuration block, e.g. `[yoda_droid]`, `[Yoda]`, `[WorkManager]`, etc., has a `loop_timeout` value which is the time in seconds that the thread should sleep between loop executions.

## `[Yoda]`
* `wallclock_expiring_leadtime`: If the user passed a wallclock time on the command line, Yoda will keep track of how long it has been running and trigger an exit before the wall clock time expires. This setting is the number of seconds ahead of the wall clock expiration that this exit should happen. The default is 300 seconds (5 minutes).

## `[WorkManager]`
* `messenger_plugin_module`: This specifies which plugin to use for messaging with Harvester. The default is the `shared_file_messenger` which uses the file system to communicate.
* `send_n_eventranges`: This tells the WorkManager how many event ranges to send when a Droid requests event ranges. Typically a value that is divisible by the number of AthenaMP workers on one node is a good choice.

## `[Droid]`
* `yampl_socket_name`: This is the yampl server name used and has to vary from node to node. The default is `EventServiceDroid{rank_num}` and Droid will replace the `{rank_num}` with the actual rank number.

## `[JobComm]`
* `get_more_events_threshold`: tells Droid when to retrieve more event ranges. The default is zero, so when droid has handed out all the event ranges it has to AthenaMP workers, it will request more ranges from Yoda. However, one might set this to some higher number to trigger the request sooner in order to avoid AthenaMP workers from waiting with no work to do.

## `[JobManager]`
* `droidSubprocessStdout`\`droidSubprocessStderr`: The AthenaMP runs in via a call to `subprocess.Popen`. These variables set the filenames to which the STDOUT and STDERR will be written. You can use variables like `{rank}` and `{PandaID}` and Droid will replace them with their local values.
* `template`: This points to the template for the actual Athena application to run. Droid receives some job description which contains the transform and its arguments. This template is used to create the executable script that is run by the `subprocess.Popen` call. It contains variables like `{transformation}`, `{jobPars}`, `{release}`, `{package}`, `{cmtConfig}`, `{gcclocation}`, `{taskID}`, `{pandaID}`, `{processingType}`, which are all replaced by Droid with their local values take from the job description.
* `run_script`: This is the name of the run script created from the `template`.
* `use_mock_athenamp`: For testing only, set to `false` otherwise.