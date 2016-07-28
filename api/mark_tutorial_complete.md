
# mark_tutorial_complete
| | |
|---|---|
| **API function** | mark_tutorial_complete |
| **Class Name:** | POGOProtos.Networking.Requests.Messages_pb2.MarkTutorialCompleteMessage |
| **File name:** | [POGOProtos/Networking/Requests/Messages/MarkTutorialCompleteMessage.proto](https://github.com/tejado/pgoapi/tree/master/pgoapi/protos/POGOProtos_src/Networking/Requests/Messages/MarkTutorialCompleteMessage.proto) |


## Input Arguments
<!--- Table START -->
| Field | Protobuf Type | Python Type | Label | Description |
| ----- | ---- | ---- | ----- | ----------- |
| tutorials_completed | POGOProtos.Enums.TutorialState | POGOProtos.Enums.TutorialState (as list) | repeated |  |
| send_marketing_emails | bool | boolean | optional |  |
| send_push_notifications | bool | boolean | optional |  |
<!--- Table END -->

## Usage Example

```python
    api.mark_tutorial_complete(
        tutorials_completed = [<input_1>, <input_2>, <input_n>],
        send_marketing_emails = <your_input>,
        send_push_notifications = <your_input>)
```






