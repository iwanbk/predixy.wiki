## Mark server as fail:
- incr server failure counter
- set fail if exceed the threshold
https://github.com/iwanbk/predixy/blob/c15f54e274afc596b8e8cd7fecac70164c95b9ec/src/Handler.cpp#L262-L265


## Choose read server
https://github.com/iwanbk/predixy/blob/c15f54e274afc596b8e8cd7fecac70164c95b9ec/src/ServerGroup.cpp#L72-L134
- online
- !fail()