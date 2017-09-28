# MSU Receive function
Each MSU must define a `recieve()` function which is to be called when a message is dequeued into that MSU.

The signature of this receive function must be:
```c
recieve(struct local_msu *self, struct msu_msg *msg)
```

The MSU may perform any action is likes with the received message. Three actions exist which warrant particular explanation.
1) Retrieving of state
2) Sending to the next MSU
3) Freeing MSU messages

## State retrieval
MSU state comes 3 forms.

First, type-specific state. Such state can be initialized in the `init_type` msu_type function, which will be called only once, on initialization of the runtime. This state should simply be stored in a static variable within the msu's source code.

Second, MSU-instance state. Such state is accessible through `self->msu_state`, and is particular to an instance of an MSU. This state can be instantiated in the `init()` msu_type function.

Finally, MSU-message state. This is state which is specific to an msu message key, and should be stored over the lifetime of a request. This state can be interacted with through three functions (declared in `src/runtime/msu_state.h`)

```c
void *msu_init_state(struct local_msu *msu, struct msu_msg_key *key, size_t size);
void *msu_get_state(struct local_msu *msu, struct msu_msg_key *key, size_t *size);
int msu_free_state(struct local_msu *msu, struct msu_msg_key *key);
```

The `key` variable in each function refers to the message's header, accessed via `msg->hdr->key`. These states are unique to an MSU's instance and the specifically mentioned key.

More information to come...

## Message passing

When an MSU has completed its execution, it may optionally want to call another MSU. That can be done through the interfaces defined in `src/runtime/msu_calls.h` (doxygen available [here](https://dedos.gitlab.io/Dedos/msu__calls_8c.html)).

These functions come in two varieties:

1) `call_*` functions, which accept a message header. These are meant to be called to continue a chain of MSU calls associated with a single message. This maintains the message's header, and adds to the list of MSUs that have accessed that specific message.

2) `init_call_*` functions, which accept a message key. These functions are meant to be used when a message *first* enters the system, to do the initial call of an MSU. To call these, first generate the key that is to be associated with the message. Note that the key is *copied* once in the function, so a locally-scoped key is fine.

Creation of a message key can be done as follows:
```c
struct msu_msg_key key;
// This will be used as the seed for the key,
// and can contain whatever info you need to 
// identify the message
struct whatever my_struct;
seed_msg_key(&my_struct, sizeof(my_struct), &key);
```

## Freeing MSU messages
Note when creating an MSU that any data created within that MSU is not automatically freed. This means that if a message is created in one MSU, then passed to a second, the second MSU must explicitly free the message's data when appropriate.

Furthermore, though the message header is created in the `init_call_*` functions, it cannot be assumed that the header is able to be freed after a call is complete. For this reason, if you are the last MSU in a chain to use a header, you must *explicitly* free that header before the MSU's receive function exits.

That said, destruction of the `msu_msg` is handled automatically, and MSUs should _never_ free the msu message itself (only the associated header, when appropriate) 