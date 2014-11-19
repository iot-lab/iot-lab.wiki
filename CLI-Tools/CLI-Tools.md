The command-line tools leverage the [[REST API]] and provide the following operations:

  command          | functions
-----------------  | -------------------------------
``auth-cli``       | configure account credentials
``experiment-cli`` | start, stop, query experiments
``node-cli``       | start, stop, reset nodes
``profile-cli``    | manage nodes configurations

Commands are self-documented, and usually have sub-commands which are also self-documented.
Use e.g. ``node-cli --help`` or ``profile-cli add --help``.

| [[CLI Tools Installation]] | [[CLI Tools Examples]] | [[CLI Tools Authentication]] |


## Synopsis

### ``auth-cli``

```
usage: auth-cli [-h] -u USERNAME [-p PASSWORD]

auth-cli command-line store your credentials.
It creates a file .iotlabrc in your home directory
with username and password options.

optional arguments:
  -h, --help            show this help message and exit
  -u USERNAME, --user USERNAME
  -p PASSWORD, --password PASSWORD
```

### ``experiment-cli``

```
usage: experiment-cli [-h] [-u USERNAME] [-p PASSWORD] [-v]
                      {submit,stop,get,load,info,wait} ...

experiment-cli command-line manage experiments on testbed.

positional arguments:
  {submit,stop,get,load,info,wait}
    submit              submit user experiment
    stop                stop user experiment
    get                 get user's experiment
    load                load and submit user experiment
    info                resources description list
    wait                wait user experiment started

optional arguments:
  -h, --help            show this help message and exit
  -u USERNAME, --user USERNAME
  -p PASSWORD, --password PASSWORD
  -v, --version         show program's version number and exit
```

### ``node-cli``

```
usage: node-cli [-h] [-u USERNAME] [-p PASSWORD] [-i EXPERIMENT_ID]
                [-l COMMAND_LIST] [-b]
                (--start | --stop | --reset | --update PATH_FILE)

optional arguments:
  -h, --help            show this help message and exit
  -u USERNAME, --user USERNAME
  -p PASSWORD, --password PASSWORD
  -i EXPERIMENT_ID, --id EXPERIMENT_ID
                        experiment id submission
  -l COMMAND_LIST, --list COMMAND_LIST
                        nodes list
  -b, --battery         battery mode for start command (dc mode by default)
  --start               start command
  --stop                stop command
  --reset               reset command
  --update PATH_FILE    firmware path file
```

### ``profile-cli``

```
usage: profile-cli [-h] [-u USERNAME] [-p PASSWORD]
                   {addwsn430,addm3,del,get,load} ...

profile-cli command-line manage profiles experimentation :
store you favourite resources configuration with combination
of a power supply mode and an automatic measure configuration
(e.g. consumption, radio, ...)

positional arguments:
  {addwsn430,addm3,del,get,load}
    addwsn430           add wsn430 user profile
    addm3               add m3 user profile
    del                 delete user profile
    get                 get user's profile
    load                load user profile

optional arguments:
  -h, --help            show this help message and exit
  -u USERNAME, --user USERNAME
  -p PASSWORD, --password PASSWORD
```
