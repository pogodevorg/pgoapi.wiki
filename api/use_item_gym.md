
# use_item_gym
| | |
|---|---|
| **API function** | use_item_gym |
| **Class Name:** | POGOProtos.Networking.Requests.Messages_pb2.UseItemGymMessage |
| **File name:** | [POGOProtos/Networking/Requests/Messages/UseItemGymMessage.proto](https://github.com/tejado/pgoapi/tree/master/pgoapi/protos/POGOProtos_src/Networking/Requests/Messages/UseItemGymMessage.proto) |


## Input Arguments
<!--- Table START -->
| Field | Protobuf Type | Python Type | Label | Description |
| ----- | ---- | ---- | ----- | ----------- |
| item_id | POGOProtos.Inventory.Item.ItemId | POGOProtos.Inventory.Item.ItemId | optional |  |
| gym_id | string | str/unicode | optional |  |
| player_latitude | double | float | optional |  |
| player_longitude | double | float | optional |  |
<!--- Table END -->

## Usage Example

```python
    api.use_item_gym(
        item_id = <your_input>,
        gym_id = <your_input>,
        player_latitude = <your_input>,
        player_longitude = <your_input>)
```






