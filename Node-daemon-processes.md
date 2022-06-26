Each essential process on a node which needs to run as a separate thread will run as a daemon, so it can run in background with user interaction from frontend or with cli commands.

These daemon processes are:

* **sync** - main syncing process which is responsible to checking and syncing blocks with other peers on network
* **miner** - node miner process which allows node owner to mine blocks and earn rewards
* **masternode** - process which ensures constant proof of service for node and earn masternode rewards
* **dapps** - process which is responsible for checking and propagating updates for hosted decentralized apps

In the future more processes can be added, i.e be daemonized for efficient work and control.

## Starting daemons

Daemon process can be started manually from the command line or automatically on each web request which comes to node. 

Processes can be configured to be enabled or disabled. 

If disabled it will not start from a web request.

When started,  the process is locked, i.e it creates its own locked folder in the tmp folder, so no other process with the same name can not be started. 

When the process is started it runs constantly or in loop until max_execution time is reached. 

Process is stopped when it is killed by termination or command, or when the lock folder is removed (manually or by command).

If a process needs to run in some intervals and work in a loop, like a sync process, it has defined max idle time which the process needs to wait before starting the next iteration.

In case of an error in the process, caught or not caught, the process will exit the current loop but will not terminate. Error can be then checked in process log or status.

Daemon is started just by calling its named entry file followed by any optional arguments. For example:

`php cli/sync.php –force`

## Controlling daemons

Daemon process can be checked and controlled via cli or web interface. From cli it can be controlled with commands:

`php cli/<name>.php –-daemon <command>`

Where command can be one of following:

* _status_ - retrieve status of process: if it is enabled, running, locked, when started, who started and basic metrics: cpu and memory usage.
* _stop_ - gracefully stops process by deleting its lock folder. It allows the process to exit after finishing its current iteration. If the process is enabled, on the next web request it will be started again.
* _kill_ - violently terminate the process by killing it. It can stop process in any state and cause some unwanted effects. If the process is enabled it will start again on the next web request.
* _enable_ - saves information that process will be enabled i.e. started on next web request if it was disabled.
* _disable_ - saves information that process will be disabled i.e will not start on next web request.
…

With the same commands daemon processes can be controlled through the web admin interface.

![image](https://user-images.githubusercontent.com/86735260/175824284-bcdbb3f7-c80f-48d7-8e1e-1b02ebed7209.png)

If the node owner does not want to run processes automatically on each web request, he can disable them all and configure them to run with cron jobs.
