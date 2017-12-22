[[CLI Tools]] > Authentication

Commands require credentials, which can be provided on the command line or read from credentials file ``~/.iotlabrc``.  Three authentication options are available, depending on which parameters are specified on the command line.

  specified on command line    |  credentials used
  -------------------------    |  ----------------
  both ``--user USERNAME`` and ``--password PASSWORD`` |  specified credentials 
  only ``--user USERNAME``     |  password read from the prompt
  no credentials specified     |  credentials read from file ``~/.iotlabrc``

File ``~/.iotlabrc`` is created with command ``iotlab-auth``, and contains md5-encoded password.