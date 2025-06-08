| Value Name | toml Type | Unreal Type |
| ---------- | --------- | ----------- |
| Category | string | enum [EAttachmentCategory](https://github.com/VelouriasMoon/SNX-Plugin/wiki/EAttachmentCategory) |
| Variation | int | int |
| bUseAnimation | bool | bool |
| EquipDataIndex | int | int |
| MaterialData | array | FFAttachmentMaterialData |

### FFAttachmentMaterialData 
| Value Name | toml Type | Unreal Type |
| ---------- | --------- | ----------- |
| Index | int | int |
| ObjectID | string | TSoftObjectPtr\<UMaterialInstance\> |