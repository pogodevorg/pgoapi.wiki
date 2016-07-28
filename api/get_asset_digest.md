
# get_asset_digest
| | |
|---|---|
| **API function** | get_asset_digest |
| **Class Name:** | POGOProtos.Networking.Requests.Messages_pb2.GetAssetDigestMessage |
| **File name:** | [POGOProtos/Networking/Requests/Messages/GetAssetDigestMessage.proto](https://github.com/tejado/pgoapi/tree/master/pgoapi/protos/POGOProtos_src/Networking/Requests/Messages/GetAssetDigestMessage.proto) |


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
    api.get_asset_digest(
        platform = <your_input>,
        device_manufacturer = <your_input>,
        device_model = <your_input>,
        locale = <your_input>,
        app_version = <your_input>)
```






