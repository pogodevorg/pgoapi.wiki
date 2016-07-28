
# get_inventory
| | |
|---|---|
| **API function** | get_inventory |
| **Class Name:** | POGOProtos.Networking.Requests.Messages_pb2.GetInventoryMessage |
| **File name:** | [POGOProtos/Networking/Requests/Messages/GetInventoryMessage.proto](https://github.com/tejado/pgoapi/tree/master/pgoapi/protos/POGOProtos_src/Networking/Requests/Messages/GetInventoryMessage.proto) |


## Input Arguments
<!--- Table START -->
| Field | Protobuf Type | Python Type | Label | Description |
| ----- | ---- | ---- | ----- | ----------- |
| last_timestamp_ms | int64 | int/long | optional |  |
| item_been_seen | int32 | int | optional |  |
<!--- Table END -->

## Usage Example

```python
    api.get_inventory(
        last_timestamp_ms = <your_input>,
        item_been_seen = <your_input>)
```






