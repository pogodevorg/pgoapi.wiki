
# disk_encounter
| | |
|---|---|
| **API function** | disk_encounter |
| **Class Name:** | POGOProtos.Networking.Requests.Messages_pb2.DiskEncounterMessage |
| **File name:** | [POGOProtos/Networking/Requests/Messages/DiskEncounterMessage.proto](https://github.com/pogodevorg/pgoapi/tree/master/pgoapi/protos/POGOProtos_src/Networking/Requests/Messages/DiskEncounterMessage.proto) |


## Input Arguments
<!--- Table START -->
| Field | Protobuf Type | Python Type | Label | Description |
| ----- | ---- | ---- | ----- | ----------- |
| encounter_id | uint64 | int/long | optional |  |
| fort_id | string | str/unicode | optional |  |
| player_latitude | double | float | optional |  |
| player_longitude | double | float | optional |  |
<!--- Table END -->

## Usage Example

```python
    api.disk_encounter(
        encounter_id = <your_input>,
        fort_id = <your_input>,
        player_latitude = <your_input>,
        player_longitude = <your_input>)
```






