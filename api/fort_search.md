
# fort_search
| | |
|---|---|
| **API function** | fort_search |
| **Class Name:** | POGOProtos.Networking.Requests.Messages_pb2.FortSearchMessage |
| **File name:** | [POGOProtos/Networking/Requests/Messages/FortSearchMessage.proto](https://github.com/tejado/pgoapi/tree/master/pgoapi/protos/POGOProtos_src/Networking/Requests/Messages/FortSearchMessage.proto) |


## Input Arguments
<!--- Table START -->
| Field | Protobuf Type | Python Type | Label | Description |
| ----- | ---- | ---- | ----- | ----------- |
| fort_id | string | str/unicode | optional |  |
| player_latitude | double | float | optional |  |
| player_longitude | double | float | optional |  |
| fort_latitude | double | float | optional |  |
| fort_longitude | double | float | optional |  |
<!--- Table END -->

## Usage Example

```python
    api.fort_search(
        fort_id = <your_input>,
        player_latitude = <your_input>,
        player_longitude = <your_input>,
        fort_latitude = <your_input>,
        fort_longitude = <your_input>)
```






