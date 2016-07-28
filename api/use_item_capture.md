
# use_item_capture
| | |
|---|---|
| **API function** | use_item_capture |
| **Class Name:** | POGOProtos.Networking.Requests.Messages_pb2.UseItemCaptureMessage |
| **File name:** | [POGOProtos/Networking/Requests/Messages/UseItemCaptureMessage.proto](https://github.com/tejado/pgoapi/tree/master/pgoapi/protos/POGOProtos_src/Networking/Requests/Messages/UseItemCaptureMessage.proto) |


## Input Arguments
<!--- Table START -->
| Field | Protobuf Type | Python Type | Label | Description |
| ----- | ---- | ---- | ----- | ----------- |
| item_id | POGOProtos.Inventory.Item.ItemId | POGOProtos.Inventory.Item.ItemId | optional |  |
| encounter_id | fixed64 | int/long | optional |  |
| spawn_point_id | string | str/unicode | optional |  |
<!--- Table END -->

## Usage Example

```python
    api.use_item_capture(
        item_id = <your_input>,
        encounter_id = <your_input>,
        spawn_point_id = <your_input>)
```






