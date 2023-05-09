# Algo
Round robin: This is the simplest and most common load balancing algorithm. It simply distributes requests evenly across all available servers.

Least connections: This algorithm sends requests to the server with the fewest active connections.

Least response time: This algorithm sends requests to the server with the fastest response time.

Weighted round robin: This algorithm is similar to round robin, but it allows you to assign weights to each server. This means that you can prioritize certain servers over others.

Hashing: This algorithm distributes requests based on a hash of the request data. This can be useful for ensuring that requests are distributed evenly across servers, even if the number of servers changes.