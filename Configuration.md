Bayt's configuration is saved and generated in `config/ApiConfiguration.json` after first start.

This is the default file to generate:
```json
{
	"ConfigVersion": 0,
	"BackendName": "Bayt API Host",
	"SecondsToUpdate": 5,
	"NetworkPort": 5899,
	"WatchedMounts": {
		"/": "Root Partition"
	}
}
```
For more details about the particular settings, check out the [getApiConfigs endpoint](https://github.com/Trip7274/Bayt_API/wiki/GET-endpoints#getapiconfigs). The configuration must be synced/updated by pinging the [updateLiveConfigs endpoint](https://github.com/Trip7274/Bayt_API/wiki/POST-endpoints#updateliveconfigs)