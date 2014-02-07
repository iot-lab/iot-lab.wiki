## Overview

The command-line tools leverage the [REST API](https://devgrenoble.senslab.info/dev-center/rest-api-docs/) and provide the following operations:

* ``auth-cli`` : configure account credentials
* ``experiment-cli`` : start, stop, query experiments
* ``node-cli`` : start, stop, reset nodes
* ``profile-cli`` : manage nodes configurations

Installation instructions are available [here](CLI Tools Installation).

Commands are self-documented, use ``--help``.


## Authentication

Commands require credentials, which can be provided on the command line or read from credentials file ``~/.senslabrc``.

Three authentication options are available, depending on which parameters are specified on the command line.

* both ``--user USERNAME`` and ``--password PASSWORD`` specified on the command line
* only ``--user USERNAME`` specified on command line => password read from the prompt
* no credentials specified on the command line => use credentials file


## Synopsis

### ``auth-cli``

```
usage: auth-cli [-h] -u USERNAME [-p PASSWORD]

auth-cli command-line store your credentials.
It creates a file .senslabrc in your home directory with username and password
options.

optional arguments:
  -h, --help            show this help message and exit
  -u USERNAME, --user USERNAME
  -p PASSWORD, --password PASSWORD
```

### ``experiment-cli``

```
usage: experiment-cli [-h] [-u USERNAME] [-p PASSWORD]
                      {submit,stop,get,load,info} ...

experiment-cli command-line manage experiments on testbed.

positional arguments:
  {submit,stop,get,load,info}
    submit              submit user experiment
    stop                stop user experiment
    get                 get user experiment
    load                load and submit user experiment
    info                testbed information for experiment submission

optional arguments:
  -h, --help            show this help message and exit
  -u USERNAME, --user USERNAME
  -p PASSWORD, --password PASSWORD
```

### ``node-cli``

```
usage: node-cli [-h] [-u USERNAME] [-p PASSWORD] [-i EXPERIMENT_ID]
                [-a COMMAND_LIST] [-b]
                (--start | --stop | --reset | --update PATH_FILE)

optional arguments:
  -h, --help            show this help message and exit
  -u USERNAME, --user USERNAME
  -p PASSWORD, --password PASSWORD
  -i EXPERIMENT_ID, --id EXPERIMENT_ID
                        experiment id submission
  -a COMMAND_LIST, --append COMMAND_LIST
                        nodes list
  -b, --battery         battery mode for start command (dc mode by default)
  --start               start command
  --stop                stop command
  --reset               reset command
  --update PATH_FILE    firmware path file
```

### ``profile-cli``

```
usage: profile-cli [-h] [-u USERNAME] [-p PASSWORD] {add,del,get,load} ...

profile-cli command-line manage profiles experimentation : store you favourite sensor nodes configuration
with combination of a power supply mode and an automatic measure configuration (e.g. polling).

positional arguments:
  {add,del,get,load}
    add                 add user profile
    del                 delete user profile
    get                 get user's profile
    load                load user profile

optional arguments:
  -h, --help            show this help message and exit
  -u USERNAME, --user USERNAME
  -p PASSWORD, --password PASSWORD

```

## Examples

```
node-cli:

    * all sensor nodes experiment
       $ node-cli --update /home/tp.hex
    * commmand list : site_name,nodeid_list
       $ node-cli --reset -a grenoble,1-34+72
    * command with several experiments with state Running
       $ node-cli -i <expid> --reset
```