
# set_favorite_pokemon
| | |
|---|---|
| **API function** | set_favorite_pokemon |
| **Class Name:** | POGOProtos.Networking.Requests.Messages_pb2.SetFavoritePokemonMessage |
| **File name:** | [POGOProtos/Networking/Requests/Messages/SetFavoritePokemonMessage.proto](https://github.com/tejado/pgoapi/tree/master/pgoapi/protos/POGOProtos_src/Networking/Requests/Messages/SetFavoritePokemonMessage.proto) |


## Input Arguments
<!--- Table START -->
| Field | Protobuf Type | Python Type | Label | Description |
| ----- | ---- | ---- | ----- | ----------- |
| pokemon_id | fixed64 | int/long | optional |  |
| is_favorite | bool | boolean | optional |  |
<!--- Table END -->

## Usage Example

```python
    api.set_favorite_pokemon(
        pokemon_id = <your_input>,
        is_favorite = <your_input>)
```






