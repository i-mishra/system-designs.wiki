**Questions:**
* Is the rate limiter a separate service or should it be implemented in application code? => Separate
* Is the rate limiter shared across multiple servers or processes? => Yes
* API requests are throttled on which property - IP, user ID, or something else? => IP

**Approach:**
- Basic flow
- Rate limiting algorithm
- Storage for maintaining the counter
- Rules management
- Rejected requests
- Distributed environment

**Details:**

<u>Basic flow:</u> The basic idea of rate limiting algorithms is simple. At the high-level, we need a counter to keep track of how many requests are sent from the same user, IP address, etc. If the counter is larger than the limit, the request is disallowed. Rate limiting is usually implemented within a component called API gateway. API gateway is a fully managed service that supports rate limiting, SSL termination, authentication, IP whitelisting, servicing static content, etc. 

![figure-4-3-FWEO2QZ7](https://user-images.githubusercontent.com/59416083/209449029-0e65878a-9015-411f-a8d2-931cf81aca83.jpg)

<u>Rate limiting algorithm:</u> Few commonly used are:
1. Token bucket: Bucket has a pre-defined capacity and new tokens are added in the bucket at preset rates periodically. Once the bucket is full, no more tokens can be added. Each request consumes a token. If no token available in bucket, request is refused. Two parameters in the algorithm are bucket size and token refill rate.
2. Leaking bucket: Similar to token bucket, this also has a bucket with fix capacity/slots. Each new request occupy one slot. We make room in bucket by evicting the entries at fixed rate. If no empty slots available in bucket, new requests are denied. Two parameters in the algorithm are bucket size and token eviction rate.
3. Fixed window counter: After the specified time interval, all the old remaining tokens are evicted and a fixed number of new tokens are added to the bucket. Each new request takes one token. When no token available in the bucket new requests are denied
4. Sliding window log: The algorithm keeps track of request timestamps. Timestamp data is usually kept in cache, such as sorted sets of Redis. When a new request comes in, remove all the outdated timestamps. Add timestamp of the new request to the log. If the log size is the same or lower than the allowed count, a request is accepted. Otherwise, it is rejected.

First 3 algorithm allows a spike in traffic at the edges of a window to cause more requests than the allowed quota to go through.
We may have multiple buckets or single bucket per user/IP based on the requirement. For e.g. if the system allows a maximum of 10,000 requests per second, it makes sense to have a global bucket shared by all requests. However if limiting applies to per user/IP, accordingly we may need to maintain buckets per user/IP.
	

<u>Storage for maintaining the counter: </u> In-memory cache would be preferred as it is fast and supports time-based expiration strategy. Thus Redis is widely used for the purpose.

<u>Rules management: </u> Rules are generally written in configuration files (like YAML or properties) and saved on disk. We can have worker threads that would periodically read from the file and load it in cache (see the detailed diagram at the end).

<u>Rejected requests: </u> In case a request is rate limited, APIs return a HTTP response code 429 (too many requests) to the client. Depending on the use cases, we may:
* enqueue the rate-limited requests to be processed later
* return the error code to the client
* drop the request/connection

The rate limiter should return the limiting criteria through HTTP headers to clients. E.g. X-Ratelimit-Remaining, X-Ratelimit-Limit, X-Ratelimit-Retry-After etc.

![figure-4-13-G2VF2RCQ](https://user-images.githubusercontent.com/59416083/209449973-1547418e-8894-4516-bd72-5d6c36b48720.jpg)

<u>Distributed environment: </u> In distributed environment we would have synchronisation issue for the counter. To handle this issue either we can use sticky sessions (which is not scalable) or use a centralised redis instance.

![figure-4-16-JQMOMJUG](https://user-images.githubusercontent.com/59416083/209449999-445914fa-0b54-446d-9647-ded047821a71.jpg)
