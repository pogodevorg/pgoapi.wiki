
# add_fort_modifier
| | |
|---|---|
| **API function** | add_fort_modifier |
| **Class Name:** | POGOProtos.Networking.Requests.Messages_pb2.AddFortModifierMessage |
| **File name:** | [POGOProtos/Networking/Requests/Messages/AddFortModifierMessage.proto](https://github.com/pogodevorg/pgoapi/tree/master/pgoapi/protos/POGOProtos_src/Networking/Requests/Messages/AddFortModifierMessage.proto) |


## Input Arguments
<!--- Table START -->
| Field | Protobuf Type | Python Type | Label | Description |
| ----- | ---- | ---- | ----- | ----------- |
| modifier_type | POGOProtos.Inventory.Item.ItemId | POGOProtos.Inventory.Item.ItemId | optional |  |
| fort_id | string | str/unicode | optional |  |
| player_latitude | double | float | optional |  |
| player_longitude | double | float | optional |  |
<!--- Table END -->

## Usage Example

```python
    api.add_fort_modifier(
        modifier_type = <your_input>,
        fort_id = <your_input>,
        player_latitude = <your_input>,
        player_longitude = <your_input>)
```






