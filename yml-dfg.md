DFGs are ultimately read into DeDos using a JSON file. However, this JSON file can be created in a more easily configurable way by using a .yml file in conjunction with `cfg_generator/dfg_from_yml.py`

A walkthrough of a sample yaml file is below.

## Machines:
This section of the file allows machines to be defined so that they can be referenced with the `*` operator throughout the file. 

The `machines` entry is not technically used in the output of the JSON, rather it is kept around for easy reference throughout the yaml file.

The `global_ctl` and `runtimes` entries must be present.
 
```yaml
machines:
    - &local
      ip: 0.0.0.0
    - &dedos01
      ip: 192.168.0.2
    - &dedos02
      ip: 192.168.0.3
    - &dedos03
      ip: 192.168.0.4
    - &dedos04
      ip: 192.168.0.5
    - &gc
      <<: *dedos03
    - &rt1
      <<: *dedos03
    - &rt2
      <<: *dedos04
    - &db
      <<: *dedos03


global_ctl:
    <<: *gc
    port: 8090 # Port on which the controller listens
               # for runtime communication

# Machine on which the statistics database is located
database:
    <<: *db
    port: 3306
    user: root
    password: root
    name: dedos

runtimes:
    1:
        <<: *rt1
        port: 4444 # Port for inter-runtime or controller communication
        n_cores: 8 # Number of physical cores
        n_pinned_threads: 8 # Number of pre-instantiated pinned worker threads
        n_unpinned_threads: 2 # Number of pre-instantiated unpinned worker threads
    2:
        <<: *rt2
        port: 4444
        n_cores: 8
        n_pinned_threads: 8
        n_unpinned_threads: 0
```
**A note about `n_[un]pinned_threads`:**

The number of pinned threads must be equal to or greater than the number
of threads containing non-blocking MSUs. 

The number of unpinned threads must be equal to or greater than the number 
of threads containing blocking MSUs.

Blocking and non-blocking MSUs must not share a thread.

```yaml
application:
    name: app_name
```

## MSU types

Here, each MSU type which may be instantiated on your runtime must be defined.

The fields for each type are described below:

``` yaml
msu_types:
    socket: # This name should be used to refer to this MSU throughout the rest of the file
        id: 10 # ID for the msu type. 
               # Must match that in the MSU type definition in the runtime
        cloneable: 2 # This MSU type can be cloned by the global controller
                     # on runtimes numbered up to this number. 
                     # (A hacky way of preventing the controller from cloning certain
                     # MSU types on certain runtimes)
        meta_routing: # Determines which MSU types this MSU is routed to on cloning
            dst_types: [read] # When a new socket MSU is cloned, it will automatically
                              # route to all existing MSUs of type 'read'

    read:
        id: 500
        meta_routing:
            source_types: [socket]
            dst_types: [http]
        dependencies:  # The listed types must be present when this MSU type is cloned
            - type: socket # There must be a socket MSU present on the same machine
                           # in order for a read MSU to be cloned there
              locality: local # This MUST be set to local, for the moment
        cloneable: 1
        colocation_group: 0 # MSUs in the same colocation group may 
                            # be placed on the same thread. A colocation group
                            # of 0 means that no other MSUs may be placed on the thread

    http:
        id: 552
        meta_routing:
            source_types: [read]
            dst_types: [regex_route]
        cloneable: 1

    regex_route:
        id: 560
        meta_routing:
            source_types: [http]
            dst_types: [regex]
        cloneable: 2
        dependencies:
            - type: regex
              locality: local

    regex:
        id: 553
        meta_routing:
            source_types: [regex_route]
            dst_types: [write]
        cloneable: 2
        dependencies:
            - type: regex_route
              locality: local

    write:
        id: 554
        meta_routing:
            source_types: [553]
        dependencies:
            - type: read
              locality: local
            - type: socket
              locality: local
        cloneable: 1
```

### MSU definition

```yaml
# This section is not used in the JSON, and is simply here so you don't have
# to repeat these fields each time
default_msus:
    - &default_msu
      vertex_type: nop # vertex_type is not currently used in the runtime
      blocking_mode: non-blocking # non-blocking MSUs are always placed on pinned threads
      runtime: 1 # Number of the runtime on which the MSU should appear

msus:
    - <<: *default_msu
      name: sock_msu
      type: socket
      blocking_mode: blocking
      thread: 1
      init_data: "8081 500" # This initial data is passed to the MSU's init() function

    - <<: *default_msu
      name: read_msu
      type: read
      thread: 2
      reps: 6 # This many copies of the MSU are created. If omitted, defaults to 1
              # Replicas are placed on subsequent threads. These MSUs are on 
              # threads 2 - 7 inclusive

    - <<: *default_msu
      name: http_msu
      type: http
      thread: 8
      init_data: "192.168.0.5 9999 5000"
      reps: 1

    - <<: *default_msu
      name: write_msu
      type: write
      thread: 9
```

## Route definitions

```yaml
# Each route must be defined here. If multiple source MSUs should send to the same
# route, put them as a list after 'from:' (e.g. from: [read, http])
routes:
    - from: sock_msu
      to: read_msu

    - from: read_msu
      to: http_msu

    - from: http_msu
      to: write_msu