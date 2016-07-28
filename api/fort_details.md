
# fort_details
| | |
|---|---|
| **API function** | fort_details |
| **Class Name:** | POGOProtos.Networking.Requests.Messages_pb2.FortDetailsMessage |
| **File name:** | [POGOProtos/Networking/Requests/Messages/FortDetailsMessage.proto](https://github.com/tejado/pgoapi/tree/master/pgoapi/protos/POGOProtos_src/Networking/Requests/Messages/FortDetailsMessage.proto) |


## Input Arguments
<!--- Table START -->
| Field | Protobuf Type | Python Type | Label | Description |
| ----- | ---- | ---- | ----- | ----------- |
| fort_id | string | str/unicode | optional |  |
| latitude | double | float | optional |  |
| longitude | double | float | optional |  |
<!--- Table END -->

## Usage Example

```python
    api.fort_details(
        fort_id = <your_input>,
        latitude = <your_input>,
        longitude = <your_input>)
```






