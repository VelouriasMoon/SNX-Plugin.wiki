| Value Name | toml Type | Unreal Type |
| ---------- | --------- | ----------- |
| MeshList | string array | TArray\<TSoftObjectPtr\<UObject\>\>
| PartsDataList | array array | TArray\<FFAttachmentPartsData\>

### FFAttachmentPartsData
| Value Name | toml Type | Unreal Type |
| ---------- | --------- | ----------- |
| MeshIndex | int | int |
| SocketName | string | FName |
| Offset | float array | FVector |
| Rotate | float array | FRotator |
| Scale | float array | FVector |