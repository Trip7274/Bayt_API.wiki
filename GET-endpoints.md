This page uses `jsonc` comments only to provide data-types in-line, so the comments won't be in the actual responses. The comments specify the internal C# type. The C# type is added to provide an idea of what the limits are (for type-safe languages) and whether you should expect decimals (as in floats). If a type ends in `?`, it may be null. (e.g, `float?`)

All paths are relative to `/api/v$ApiVersion/` (e.g, `/api/v0/`).

Bayt currently has 4 GET endpoints:

# getMountsList
Description: Get the list of mounts currently watched. Does not sync with the config file.

Takes:
- None

Returns: 1 `Dictionary<string, string>`, formatted as:
```json
{
	"/": "Root Partition"
}
```
The key is the mountpoint, while the value is the user's specified label for it. Defaults to "Mount"

---
# getApiConfigs
Description: Fetch the current, live configuration.

Takes:
- None

Returns: `Dictionary<string, dynamic>`
```jsonc
{
	"ConfigVersion": 0, // byte
	"BackendName": "Bayt API Host",
	"SecondsToUpdate": 5, // ushort
	"NetworkPort": 5899, // ushort
	"WatchedMounts": {
		"/": "Root Partition"
	}
}
```
- "ConfigVersion": Matches the server's API version.
- "BackendName": The user-specified name for this instance of Bayt.
- "SecondsToUpdate": Cache lifespan in seconds. Set to 0 to effectively disable the cache.
- "NetworkPort": The server will try to use this the next time it starts, however it currently just crashes if it's unavailable.
- "WatchedMounts": List of watched mounts. Should contain the same info as `/getMountsList/`.

---

# getStats
Description: Get a selection or all the current system stats.

Takes:
(This will be changed in the future)
- Optional `Dictionary<string, List<string>>`, formatted like this:
	```jsonc
	// Content-Type: "application/json"
	{
		"Stats": ["Meta", "System", "CPU", "GPU", "Memory", "Mounts"] // You can pick and choose any
	}
	```
	- `"All"` or the absence of any body can be used as a shorthand for all stats. (Content-Type is unnecessary if the body is empty)
	- Do note that `"GPU"` is relatively quite time-expensive. 
Efforts to improve this may be made in the future, but aren't the focus at the moment as it only adds ~400ms.
	- Unrecognized stats will simply be returned as: `{ "$BadStat": [{}] }`
	- Invalid JSON will be considered as `"All"`

Returns: Up to 6 nested dictionaries (`Dictionary<string, Dictionary<string, dynamic>>`), which are:
1. "Meta": (Contains meta info about the API server or its general configuration)
	```jsonc
	[{
		"Version": "0.x.y",
		"ApiVersion": 0, // byte
		"LastUpdate": "2025-05-08T12:30:17.7108115Z",
		"NextUpdate": "2025-05-08T12:30:22.7108115Z",
		"DelaySec": 5, // ushort
	}]
    ```
    - "Version": The server's full current version. Bayt uses Semver with the first number indicating the compatible API version.
    - "ApiVersion": Matches the server's compatible API version.
    - "LastUpdate": JS date value (UTC) referring to when was the last cache refresh cycle.
    - "NextUpdate": JS date value (UTC) referring to when *the next* cache refresh cycle will happen.
    - "DelaySec": How many seconds long the cache's lifespan is.

1. "System": (Contains general system info)
	```jsonc
	[{
		"Hostname": "Trips-PC",
		"DistroName": "CachyOS",
		"KernelName": "Linux",
		"KernelVersion": "6.15.0-rc5-1-cachyos-rc",
		"KernelArch": "x86_64"
	}]
	```
	- "Hostname": The hostname the user's machine reports using `uname -n`.
	- "DistroName": The user's distro name as reported by [getSys.sh](https://github.com/Trip7274/Bayt_API/blob/main/Bayt_API/scripts/getSys.sh).
	- "KernelName": The kernel name as reported by `uname -s`.
	- "KernelVersion": The kernel's release as reported by `uname -r`.
	- "KernelArch": The kernel/machine's architecture as reported by `uname -m`

1. "CPU": [Fetched by: [getCpu.sh](https://github.com/Trip7274/Bayt_API/blob/main/Bayt_API/scripts/getCpu.sh)]
	```jsonc
	[{
		"Name": "AMD Ryzen 5 7600X 6-Core Processor",
		"UtilPerc": 23.5, // float
		"CoreCount": 6, // ushort
		"ThreadCount": 12 // ushort
	}]
	```
	- "Name": The CPU's pretty name.
	- "UtilPerc": The CPU's total utilization percentage.
	- "CoreCount": Amount of Physical CPU cores.
	- "ThreadCount": Amount of logical CPU cores (threads).

1. "GPU": (Array with as many elements as there are GPUs in the user's system) [Fetched by [getGpu.sh](https://github.com/Trip7274/Bayt_API/blob/main/Bayt_API/scripts/getGpu.sh)]
	```jsonc
	[{
		"Name": "NVIDIA GeForce RTX 4070 Ti", // String?
		"Brand": "NVIDIA", // String
		"IsMissing": false, // Boolean

		"OverallUtilPerc": 29, // float? unless otherwise
		"VramUtilPerc": 14,
		"VramTotalBytes": 12878610432, // ulong?
		"VramUsedBytes": 2302672896, // ulong?
		"EncoderUtilPerc": 0,
		"DecoderUtilPerc": 0,
		"VideoEnhanceUtilPerc": null,

		"GraphicsFrequencyMHz": 990,
		"EncoderDecoderFrequencyMHz": 1890,

		"PowerUseWatts": 33.24,
		"TemperatureC": 46 // sbyte?
	}]
	```
	- Note! Please read through `getGpu.sh`'s header to know when certain fields will be null and what they are. The only two required fields are `Brand` and `IsMissing`. Check them before processing future data.
	- "Name": Pretty name of the GPU.
	- "Brand": Either "AMD", "Intel", or "NVIDIA", denoting the manufacturer of the GPU. Use this to judge what fields will be null and what won't be.
	- "IsMissing": Boolean that flags if there was an error preventing the fetching of other GPU stats. **Should be checked before expecting any other data to be available**

1. "Memory": [Fetched by [getMem.sh](https://github.com/Trip7274/Bayt_API/blob/main/Bayt_API/scripts/getMem.sh)]
	```jsonc
	[{
		"AvailableMemoryBytes": 20398158643, // ulong
		"UsedMemoryBytes": 12309338522, // ulong
		"TotalMemoryBytes": 32707497165, // ulong
		"PercUsed": 37 // byte
	}]
	```
	- ["Available memory" should not be confused with "Free memory"](https://www.linuxatemyram.com/)

1. "Mounts": (Array with as many elements as there are watched mounts in the configuration)
	```jsonc
	[{
		"DeviceName": "Lexar SSD NM790 4TB", // String?
		"MountPoint": "/", // String
		"MountName": "Root Partition", // String
		"DevicePath": "/dev/nvme1n1p3", // String?
		"Filesystem": "btrfs", // String?

		"IsMissing": false, // Boolean

		"UsedDiskBytes": 89374961664, // ulong?
		"FreeDiskBytes": 179059445760, // ulong?
		"TotalDiskBytes": 268434407424, // ulong?
		"PercUsed": 33, // Number?/byte?

		"TemperatureLabel": "Composite", // String?
		"TemperatureC": 46.85, // float?
		"TemperatureMinC": -273.15, // float?
		"TemperatureMaxC": 89.85, // float?
		"TemperatureCritC": 94.85 // float?
	}]
	```
	- "DeviceName": The manufacturer's specified model name (Fetched from the disk's `/sys/class/hwmon` directory)
	- "MountPoint": The specific mountpoint as specified by the user's config
	- "MountName": The user's specified label for the mount. Falls back to "Mount" if unset.
	- "DevicePath": The specific device file for this partition.
	- "Filesystem": This partition's filesystem.
	- "IsMissing": True if there was an error fetching this mount's data. Check before processing any other data.
	- "UsedDiskBytes": Self-explanatory, will skip this section.
	- "TemperatureLabel": Currently only fetches the first label in the device's `/sys/class/hwmon` directory. Set by the manufacturer.
	- "TemperatureC": First temperature sensor's reading in Celsius.
	- "TemperatureMinC": Self-reported minimum temperature for the drive/sensor.
	- "TemperatureMaxC": Self-reported maximum temperature for the driver/sensor.
	- "TemperatureCritC": Self-reported Critical temperature for the driver/sensor.

Example full output:
```json
{
	"Meta":
	[{
		"Version": "0.5.7",
		"ApiVersion": 0,
		"LastUpdate": "2025-05-17T22:51:55.4444401Z",
		"NextUpdate": "2025-05-17T22:51:55.4444401Z",
		"DelaySec": 0
	}],
	"System":
	[{
		"Hostname": "Trips-PC",
		"Distroname": "CachyOS",
		"KernelName": "Linux",
		"KernelVersion": "6.15.0-rc6-1-cachyos-rc",
		"KernelArch": "x86_64"
	}],
	"CPU":
	[{
		"Name": "AMD Ryzen 5 7600X 6-Core Processor",
		"UtilPerc": 18.7109,
		"CoreCount": 6,
		"ThreadCount": 12
	}],
	"GPU": 
	[{
		"Name": "NVIDIA GeForce RTX 4070 Ti",
		"Brand": "NVIDIA",
		"IsMissing": false,
		"GraphicsUtilPerc": 29,
		"VramUtilPerc": 14,
		"VramTotalBytes": 12878610432,
		"VramUsedBytes": 2302672896,
		"EncoderUtilPerc": 0,
		"DecoderUtilPerc": 0,
		"VideoEnhanceUtilPerc": null,
		"GraphicsFrequency": 2115,
		"EncDecFrequency": 1890,
		"PowerUse": 46.59,
		"TemperatureC": 51
	},
	{
		"Name": "AMD Radeon Graphics",
		"Brand": "AMD",
		"IsMissing": false,
		"GraphicsUtilPerc": 0,
		"VramUtilPerc": 2.9296875,
		"VramTotalBytes": 536870912,
		"VramUsedBytes": 15728640,
		"EncoderUtilPerc": 0,
		"DecoderUtilPerc": null,
		"VideoEnhanceUtilPerc": null,
		"GraphicsFrequency": 2200,
		"EncDecFrequency": null,
		"PowerUse": 14,
		"TemperatureC": 66
	}],
	"Memory":
	[{
		"TotalMemory": 32707473408,
		"UsedMemory": 6353399808,
		"AvailableMemory": 19738890240,
		"UsedMemoryPercent": 19
	}],
	"Mounts": 
	[{
		"DeviceName": "Lexar SSD NM790 4TB",
		"MountPoint": "/",
		"MountName": "Root Partition",
		"DevicePath": "/dev/nvme0n1p3",
		"FileSystem": "btrfs",
		"IsMissing": false,
		"TotalSize": 268434407424,
		"FreeSize": 156394438656,
		"UsedSize": 112039968768,
		"UsedSizePercent": 41,
		"TemperatureLabel": "Composite",
		"TemperatureC": 47.85,
		"TemperatureMinC": -273.15,
		"TemperatureMaxC": 89.85,
		"TemperatureCritC": 94.85
	}]
}
```