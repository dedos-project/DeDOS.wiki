# **DataPlane Profiler**

The dataplane profiler records event timestamps from the viewpoint of each queue item as it moves through various MSUs on the DeDoS runtime. It supports the following events defined as enum in `include/data_plane_profiling.h`

```
typedef enum {
    ENQUEUE = 0, //item is enqueued in MSUs queue
    DEQUEUE,     //item is dequeued by thread loop for processing
    REMOTE_SEND, //item sent over TCP connection b/w runtimes
    REMOTE_RECV, //item received over TCP conn b/w runtimes
    DEDOS_ENTRY, //the first time a packet (request) enters dedos system
    DEDOS_EXIT   //when the response leaves the dedos system
} enum_dataplane_op_id;
```

## **Using Dataplane Profiler**

### *__Changes required in code__*

The runtime automatically adds `ENQUEUE` and `DEQUEUE` events when calling queue enqueue and dequeue functions. The additions that are required by MSU authors are following:

1.  Assign `request_id` to incoming data when it enters the DeDoS system. Since DeDoS works on queue item, at any entry point to DeDoS it stores the received data in a queue_item. Wherever this is done for your data flow, the following needs to be added. e.g. At any `recv()` poll that reads from an accepted socket. (you can skip tracking the entry in `check_comm_sockets()` since it only accepts a new connection and there is no actual data transfer involved. 

2.  Call log_dp_event() to log the DEDOS_ENTRY event.
3.  **DON'T FORGET THE #ifdef**
```
#ifdef DATAPLANE_PROFILING
                        queue_item_variable->dp_profile_info.dp_id = get_request_id();
                        log_dp_event(-1, DEDOS_ENTRY, &queue_item_variable->dp_profile_info);
#endif
```
4.  Update your MSUs' deserialize function to log `REMOTE_RECV` event when data is received from remote runtime. 
```
#ifdef DATAPLANE_PROFILING
        //recvd is the msu_queue_item malloced variable 
        memset(recvd, 0, sizeof(*recvd));
        recvd->dp_profile_info.dp_seq_count = msg->payload_seq_count;
        recvd->dp_profile_info.dp_id = msg->payload_request_id;
        log_debug("Recieved request id from remote runtime: %lu, seq: %d",
                  recvd->dp_profile_info.dp_id,recvd->dp_profile_info.dp_seq_count);
        log_dp_event(self->id, REMOTE_RECV, &recvd->dp_profile_info);
#endif
```
5.  Log `DEDOS_EXIT` event wherever in your data-flow, data exits the DeDoS system and sends out the response. e.g. this would be after the `send()` function called on client socket.


### *__Compiling DeDoS with Data-plane profiling enabled__*

Just enable DATAPLANE_PROFILING while doing make. By default DATAPLANE_PROFILING is **disabled.**

`make DATAPLANE_PROFILING=1`
