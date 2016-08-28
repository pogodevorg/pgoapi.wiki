
# download_remote_config_version
| | |
|---|---|
| **API function** | download_remote_config_version |
| **Class Name:** | POGOProtos.Networking.Requests.Messages_pb2.DownloadRemoteConfigVersionMessage |
| **File name:** | [POGOProtos/Networking/Requests/Messages/DownloadRemoteConfigVersionMessage.proto](https://github.com/pogodevorg/pgoapi/tree/master/pgoapi/protos/POGOProtos_src/Networking/Requests/Messages/DownloadRemoteConfigVersionMessage.proto) |


## Input Arguments
<!--- Table START -->
| Field | Protobuf Type | Python Type | Label | Description |
| ----- | ---- | ---- | ----- | ----------- |
| platform | POGOProtos.Enums.Platform | POGOProtos.Enums.Platform | optional |  |
| device_manufacturer | string | str/unicode | optional |  |
| device_model | string | str/unicode | optional |  |
| locale | string | str/unicode | optional |  |
| app_version | uint32 | int/long | optional |  |
<!--- Table END -->

## Usage Example

```python
    api.download_remote_config_version(
        platform = <your_input>,
        device_manufacturer = <your_input>,
        device_model = <your_input>,
        locale = <your_input>,
        app_version = <your_input>)
```






