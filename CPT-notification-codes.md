For the time being the CPT notification is mandatory because Android requires foreground services to have a user visible notification. This will most likely change in the future when discovery will be implemented using [JobScheduler](https://developer.android.com/reference/android/app/job/JobScheduler.html).

The format is a bit different for P2P client and P2P server.

### Client
```
[D?][X][Y][Z][U][V]
  |  |  |  |  |  | 
  |  |  |  |  |  +----- name or croco id of the server chosen to connect to
  |  |  |  |  +-------- number of servers to connect to, i.e. the number of servers which the client considers to request connection to
  |  |  |  +----------- number of available devices with new data
  |  |  +-------------- number of devices with old (ignored) data
  |  +----------------- number of devices with unknown data (CPT is waiting for their data)
  +-------------------- P2P discovery enabled / disabled
```
### Server
```
[D?][X][Y][Z][U]
  |  |  |  |  |
  |  |  |  |  |
  |  |  |  |  +----- number of clients to create group for (if one: client's name), i.e. the number of clients the server assumes to receive connections from
  |  |  |  +-------- number of available devices with new data
  |  |  +----------- number of devices with old (ignored) data
  |  +-------------- number of devices with unknown data (CPT is waiting for their data)
  +----------------- P2P discovery enabled / disabled
```
