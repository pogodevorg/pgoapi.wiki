
# get_incense_pokemon
| | |
|---|---|
| **API function** | get_incense_pokemon |
| **Class Name:** | POGOProtos.Networking.Requests.Messages_pb2.GetIncensePokemonMessage |
| **File name:** | [POGOProtos/Networking/Requests/Messages/GetIncensePokemonMessage.proto](https://github.com/tejado/pgoapi/tree/master/pgoapi/protos/POGOProtos_src/Networking/Requests/Messages/GetIncensePokemonMessage.proto) |


## Input Arguments
<!--- Table START -->
| Field | Protobuf Type | Python Type | Label | Description |
| ----- | ---- | ---- | ----- | ----------- |
| player_latitude | double | float | optional |  |
| player_longitude | double | float | optional |  |
<!--- Table END -->

## Usage Example

```python
    api.get_incense_pokemon(
        player_latitude = <your_input>,
        player_longitude = <your_input>)
```






