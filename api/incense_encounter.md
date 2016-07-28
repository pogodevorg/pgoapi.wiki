
# incense_encounter
| | |
|---|---|
| **API function** | incense_encounter |
| **Class Name:** | POGOProtos.Networking.Requests.Messages_pb2.IncenseEncounterMessage |
| **File name:** | [POGOProtos/Networking/Requests/Messages/IncenseEncounterMessage.proto](https://github.com/tejado/pgoapi/tree/master/pgoapi/protos/POGOProtos_src/Networking/Requests/Messages/IncenseEncounterMessage.proto) |


## Input Arguments
<!--- Table START -->
| Field | Protobuf Type | Python Type | Label | Description |
| ----- | ---- | ---- | ----- | ----------- |
| encounter_id | int64 | int/long | optional |  |
| encounter_location | string | str/unicode | optional |  |
<!--- Table END -->

## Usage Example

```python
    api.incense_encounter(
        encounter_id = <your_input>,
        encounter_location = <your_input>)
```






