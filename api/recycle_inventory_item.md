
# recycle_inventory_item
| | |
|---|---|
| **API function** | recycle_inventory_item |
| **Class Name:** | POGOProtos.Networking.Requests.Messages_pb2.RecycleInventoryItemMessage |
| **File name:** | [POGOProtos/Networking/Requests/Messages/RecycleInventoryItemMessage.proto](https://github.com/tejado/pgoapi/tree/master/pgoapi/protos/POGOProtos_src/Networking/Requests/Messages/RecycleInventoryItemMessage.proto) |


## Input Arguments
<!--- Table START -->
| Field | Protobuf Type | Python Type | Label | Description |
| ----- | ---- | ---- | ----- | ----------- |
| item_id | POGOProtos.Inventory.Item.ItemId | POGOProtos.Inventory.Item.ItemId | optional |  |
| count | int32 | int | optional |  |
<!--- Table END -->

## Usage Example

```python
    api.recycle_inventory_item(
        item_id = <your_input>,
        count = <your_input>)
```






