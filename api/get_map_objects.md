
# get_map_objects
| | |
|---|---|
| **API function** | get_map_objects |
| **Class Name:** | POGOProtos.Networking.Requests.Messages_pb2.GetMapObjectsMessage |
| **File name:** | [POGOProtos/Networking/Requests/Messages/GetMapObjectsMessage.proto](https://github.com/tejado/pgoapi/tree/master/pgoapi/protos/POGOProtos_src/Networking/Requests/Messages/GetMapObjectsMessage.proto) |


## Input Arguments
<!--- Table START -->
| Field | Protobuf Type | Python Type | Label | Description |
| ----- | ---- | ---- | ----- | ----------- |
| cell_id | uint64 | int/long (as list) | repeated |  |
| since_timestamp_ms | int64 | int/long (as list) | repeated |  |
| latitude | double | float | optional |  |
| longitude | double | float | optional |  |
<!--- Table END -->

## Usage Example

```python
    api.get_map_objects(
        cell_id = [<input_1>, <input_2>, <input_n>],
        since_timestamp_ms = [<input_1>, <input_2>, <input_n>],
        latitude = <your_input>,
        longitude = <your_input>)
```






