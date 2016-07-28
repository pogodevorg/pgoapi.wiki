
# nickname_pokemon
| | |
|---|---|
| **API function** | nickname_pokemon |
| **Class Name:** | POGOProtos.Networking.Requests.Messages_pb2.NicknamePokemonMessage |
| **File name:** | [POGOProtos/Networking/Requests/Messages/NicknamePokemonMessage.proto](https://github.com/tejado/pgoapi/tree/master/pgoapi/protos/POGOProtos_src/Networking/Requests/Messages/NicknamePokemonMessage.proto) |


## Input Arguments
<!--- Table START -->
| Field | Protobuf Type | Python Type | Label | Description |
| ----- | ---- | ---- | ----- | ----------- |
| pokemon_id | fixed64 | int/long | optional |  |
| nickname | string | str/unicode | optional |  |
<!--- Table END -->

## Usage Example

```python
    api.nickname_pokemon(
        pokemon_id = <your_input>,
        nickname = <your_input>)
```






