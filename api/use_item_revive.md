
# use_item_revive
| | |
|---|---|
| **API function** | use_item_revive |
| **Class Name:** | POGOProtos.Networking.Requests.Messages_pb2.UseItemReviveMessage |
| **File name:** | [POGOProtos/Networking/Requests/Messages/UseItemReviveMessage.proto](https://github.com/tejado/pgoapi/tree/master/pgoapi/protos/POGOProtos_src/Networking/Requests/Messages/UseItemReviveMessage.proto) |


## Input Arguments
<!--- Table START -->
| Field | Protobuf Type | Python Type | Label | Description |
| ----- | ---- | ---- | ----- | ----------- |
| item_id | POGOProtos.Inventory.Item.ItemId | POGOProtos.Inventory.Item.ItemId | optional |  |
| pokemon_id | fixed64 | int/long | optional |  |
<!--- Table END -->

## Usage Example

```python
    api.use_item_revive(
        item_id = <your_input>,
        pokemon_id = <your_input>)
```






