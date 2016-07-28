
# use_item_potion
| | |
|---|---|
| **API function** | use_item_potion |
| **Class Name:** | POGOProtos.Networking.Requests.Messages_pb2.UseItemPotionMessage |
| **File name:** | [POGOProtos/Networking/Requests/Messages/UseItemPotionMessage.proto](https://github.com/tejado/pgoapi/tree/master/pgoapi/protos/POGOProtos_src/Networking/Requests/Messages/UseItemPotionMessage.proto) |


## Input Arguments
<!--- Table START -->
| Field | Protobuf Type | Python Type | Label | Description |
| ----- | ---- | ---- | ----- | ----------- |
| item_id | POGOProtos.Inventory.Item.ItemId | POGOProtos.Inventory.Item.ItemId | optional |  |
| pokemon_id | fixed64 | int/long | optional |  |
<!--- Table END -->

## Usage Example

```python
    api.use_item_potion(
        item_id = <your_input>,
        pokemon_id = <your_input>)
```






