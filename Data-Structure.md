CS240

##User Table
| Name | Value | Desc | 
| --- | --- | --- |
| Username | String |   |
| Email | String |  |
| Type | Int | Default 0 |
| Websites | Array of UUId |  |

##Website Table
| Name | Value | Desc | 
| --- | --- | --- |
| WebsiteID | UUID |   |
| Name | String |  |
| URL | String |  |
| Contents | Array of UUId |  |

##Contents Table
| Name | Value | Desc | 
| --- | --- | --- |
| Websiteid | UUID  | of Websites |
| Contentid | UUID |  |
| Name | Varchar(64) |  |
|Content | Blob | Will be a blob of html |