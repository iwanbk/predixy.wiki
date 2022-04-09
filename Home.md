## Mark server as fail:
- incr server failure counter on EventError
- set fail if exceed the threshold
https://github.com/iwanbk/predixy/blob/c15f54e274afc596b8e8cd7fecac70164c95b9ec/src/Handler.cpp#L262-L265

### if failed:
- not being used in read server
- not being used in getPrivateConnection & getShareConnection

## Mark server as fail:
apparently never happen in cluster server pool

## Mark connection as not good:

### if not good
- post EventError

## Choose read server
https://github.com/iwanbk/predixy/blob/c15f54e274afc596b8e8cd7fecac70164c95b9ec/src/ServerGroup.cpp#L72-L134
- online
- !fail()