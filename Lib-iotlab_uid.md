IoT-LAB nodes feature an easy-to-use 16 bits unique ID which can be handy e.g. for logging or defining well-known addresses.

The ``iotlab_uid`` mechanism is based on the node's underlying ``uid`` chip API and is exposed as simple ``static inline`` for C code to use.  Provided UIDs are guaranteed to be unique for a given node type (M3, A8-M3, or WSN430).

The code for M3 nodes is available [here](https://github.com/iot-lab/openlab/commit/4e01ae9e9c302b7a58b007ecdb811940a66a2d80), sample usage is available [here](https://github.com/iot-lab/openlab/tree/master/appli/iotlab_tests/test_uids).

The definition is as follows:
```C
static inline uint16_t iotlab_uid() {
    return (uid->uid8[8] | (uid->uid8[10] << 7)) << 8 | uid->uid8[9];
}
```