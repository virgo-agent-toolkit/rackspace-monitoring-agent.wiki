https://github.com/racker/virgo/tree/master/check

# Documented
http://docs.rackspace.com/cm/api/v1.0/cm-devguide/content/appendix-check-types.html

# To-be Formally Documented
* [agent.apache](./agent.apache)
## agent.apache

Agent basic application check that parses /server-status?auto to see how well the server is doing

http://httpd.apache.org/docs/current/mod/mod_status.html

Attributes:
* url (optional): URL (defaults to http://127.0.0.1/server-status?auto)
* timeout (optional): Plugin execution timeout in milliseconds

Metrics
* busy_workers - workers - uint64
* bytes_per_request - bytes - uint64
* bytes_per_second - bytes - uint64
* closing
* cpu_load - percent - double
* dns
* gracefully_finishing
* idle
* idle_workers - workers - uint64
* keep_alive
* logging
* open
* reading
* requests_per_second 
* sending
* starting
* (not found in metrics) requests - requests - double
* total_access - gauge - accesses
* total_kbytes - kilobytes - uint64
* uptime - milliseconds - uint64
* waiting

# To-be Tested
* agent.mysql
* agent.redis
* agent.mssql_version
* agent.mssql_database
* agent.mssql_buffer_manager
* agent.mssql_sql_statistics
* agent.mssql_memory_manager
* agent.mssql_plan_cache

