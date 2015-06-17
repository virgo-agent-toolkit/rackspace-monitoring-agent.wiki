Agent basic application check that parses /server-status?auto to see how well the server is doing

* "Source code":https://github.com/racker/virgo/blob/master/check/apache.lua
* "Apache documentation":http://httpd.apache.org/docs/current/mod/mod_status.html
* "Rackspace Knowledge Center article on apache status":http://www.rackspace.com/knowledge_center/article/enabling-and-using-apaches-modstatus-on-debian-and-ubuntu

## Attributes:

|_.Field|_.Description|_.Validation|
|url|Server host|String, Optional (default 'http://127.0.0.1/server-status?auto')|
|timeout|Plugin execution timeout in milliseconds|Numeric, Optional (default: 3306)"|

## Metrics:

Averages giving the number of requests per second, the number of bytes served per second and the average number of bytes per request

|_.Metric|_.Description|_.Type|
|busy_workers |The number of workers serving requests| Int64 |
| bytes_per_request | Averages giving the number of request per second, the number of bytes served second | Int64 |
|bytes_per_second|Averages giving the numeber of requests per second, the number of bytes per request|Int64|
|closing| The number of workers closing connection|Int64|
|cpu_load|Total percentage of CPU used by workers|Double|
|dns| The number of workers performing DNS lookup |Int64|
|gracefully_finishing| The number of workers gracefully finishing | Int64|
|idle| The number of idle cleanup of workers |Int64|
|idle_workers| The number of idle worker |Int64|
|keep_alive| The number of workers kept alive (reading) | Int64|
|logging| The number of workers logging | Int64|
|open| The number of workers with no current process |Int64|
|reading| The number of workers reading request |Int64|
|requests_per_second|Number of requests per second|Int64|
|sending| The number of workers sending reply | Int64|
|starting| The number of workers starting up | Int64|
|total_access| Total number of accesses served| Int64|
|total_kbytes| Total kilobytes served|Int64|
|uptime|Time since the last start/restart in milliseconds|Int64|
|waiting| The number of workers waiting for connection | Int64|

## Todo

* Verify the description
* Link from the KC article and fix a link on that page
* (not found in metrics) requests - requests - double
