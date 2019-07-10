Effort over past three month or so was mostly to refactor code into scalable controller+services+repository modules. 
Main milestone of Persistence Configuration is mostly set up. (missing minor impl details).

Work still outstanding:
1. Entire front-end
2. API call for walker to complete the trip
3. Syncing JVM maps (logged in users/open assignments) with cloud maps
4. Investigate (transient?) Student/Walker getRole
5. list of queries that API should provide
6. Other student services possible (view past reqs impl)
7. Turn on @Async for async calls