# Create

| Status | Code | Name | Return |
| -- | -- | -- | -- |
| ✅ | 201 | Created | Created object |
| 🛑 | 400 | Bad Request | Failure detail (input parameters validation) |
| 🛑 | 409 | Conflict | Failure detail (already exists) |

# Update / Patch

| Status | Code | Name | Return |
| -- | -- | -- | -- |
| ✅ | 200 | Ok | Updated object |
| 🛑 | 400 | Bad Request | Failure detail (input parameters validation) |
| 🛑 | 404 | Not Found | Failure detail (not exist) |
