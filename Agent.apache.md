Agent basic application check that parses /server-status?auto to see how well the server is doing

http://httpd.apache.org/docs/current/mod/mod_status.html

Attributes:
* url (optional): URL (defaults to http://127.0.0.1/server-status?auto)
* timeout (optional): Plugin execution timeout in milliseconds

Metrics
| Metric | Description | Type |
|--------|-------------|------|
|busy_workers|Number of workers that are busy|Int64|
|bytes_per_request|Number of bytes per request|Int64|
|bytes_per_second|Number of bytes per second|Int64|
|closing| ?                  |Int64|
|cpu_load|Recent percentage of CPU time|Double|
|dns| ? |Int64|
|gracefully_finishing| ? | Int64|
|idle| ? |Int64|
|idle_workers| Number of workers that are idle|Int64|
|keep_alive| ? | Int64|
|logging| ? | Int64|
|open| ? |Int64|
|reading| ? |Int64|
|requests_per_second|Number of requests per second|Int64| 
|sending| ? | Int64|
|starting| ? | Int64|
|total_access| Total number of accesses| Int64|
|total_kbytes| Total kilobytes transferred|Int64|
|uptime|Uptime of the server in milliseconds|Int64|
|waiting| ? | Int64|

* (not found in metrics) requests - requests - double
