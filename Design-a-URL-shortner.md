**Questions:**
* What is the traffic volume or number URLs created per day? => 100 million records/day
* What characters are allowed in the shortened URL? => (0-9)(a-z)(A-Z)
* How long a shortend URL maintained? => 10 years

**Some Estimations:**

Write operation: 100 million URLs are generated per day
We must support 100 million(10^6) * 365 * 10 = 365*10^9 = 365 billion records.
Assume average URL length is 100 characters
Storage requirement over 10 years: 365 billion * 100 bytes = 36.5 TB

**API Endpoints:**
* API to create the shortened URL: `POST api/v1/data/shorten`. This takes the long URL in body as input  `{longUrl: longURLString}`
* API to get the long/redirect URL: `GET api/v1/{shortUrl}`

**301 vs 302 Redirections:**
* 301 redirect: A 301 redirect shows that the requested URL is “permanently” moved to the long URL. Since it is permanently redirected, the browser caches the response, and subsequent requests for the same URL will not be sent to the URL shortening service. It helps reduce load on server.
* 302 redirect: A 302 redirect means that the URL is “temporarily” moved to the long URL, meaning that subsequent requests for the same URL will again be sent to the URL shortening service first.  This is useful if server intends to have more data for analytics.

**URL Shortening:**

We should first find the length of short URL that will meet the criteria. 
> Number of allowed characters = 62 (0-9, a-z, A-Z)
> <br>Number of records to be accommodated = 365 billion
> <br>Minimum Length of short URL = 7 (62^6 < 365*10^9 < 62^7)

Now, we need a function f(x) which takes the long URL and returns the short URL of length upto 7. One straight forward approach is to create a UUID smaller than 67^7 and convert that to base62 (since 62 allowed characters) value. E.g.
> We map the characters like this: 0-0, ..., 9-9, 10-a, 11-b, ..., 35-z, 36-A, ..., 61-Z, where ‘a’ stands for 10, ‘Z’ stands for 61, etc.
> <br>Say UUID = 11157
> <br>11157 = 2 x 62^2 + 55 x 62^1 + 59 x 62^0 = [2, 55, 59] -> [2, T, X]
> <br>Thus the short URL would be 2TX.

**Flow Diagram:**

![figure-8-7-A3ZKM2XP](https://user-images.githubusercontent.com/59416083/209809119-1783239c-dc88-4c51-a4b9-c8e618056c23.svg)

**Storage:**

Considering the volume, we need to store the values in relation database. The simplified version of the table contains 3 columns: id, shortURL, longURL. As there will be more reads than write, we also should be maintaining the cache.




