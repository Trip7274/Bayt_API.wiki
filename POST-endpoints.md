All of these require the Content-Type header to be set to `application/json`, otherwise a 400 status code will be returned.

All paths are relative to `/api/v0/`.

Bayt currently has 2 POST endpoints:

# editConfig
Takes: `Dictionary<string, string>`
```jsonc
// Content-Type = "application/json"
{
	"$ConfigKeyName": "$NewConfigValue" // Can be any type
	// e.g, "SecondsToUpdate": 5
}
```
"$ConfigKeyName" Must be a valid, existing config key/name, otherwise this will have no effect.

Returns a 204 status code.

---

# addMounts
Takes: `Dictionary<string, string>`
```jsonc
// Content-Type = "application/json"
{
	"$MountpointPath": "MountpointLabel" // Can be null
	// e.g, "/home": "Home Partition"
}
```
If the dictionary contains less than one elements, will return a 400 status code.

Updates the live config and returns a 204 status code.

---

# updateLiveConfigs
Takes: None

Returns: 204 Status Code

Updates the live (in-memory) configuration from the in-disk file.