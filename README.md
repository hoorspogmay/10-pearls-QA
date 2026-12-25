# API Testing: JSONPlaceholder

Functional API tests in Postman and a basic load test in JMeter 5.6.3, run against https://jsonplaceholder.typicode.com

## Files
- `JSONPlaceholder API Tests.postman_collection.json`: Postman collection (`baseUrl` is a collection variable, no environment needed)
- `load-test.jmx`: JMeter test plan
- `screenshots/`: test results

## How to run
**Postman:** Import the collection JSON, click the collection, then Run.

**JMeter:** Open `load-test.jmx` and press Start.

## Postman tests
| Request | Method | Expected status |
|---|---|---|
| Get all posts | GET /posts | 200 |
| Get single post | GET /posts/1 | 200 |
| Create post | POST /posts | 201 |
| Update post | PUT /posts/1 | 200 |
| Delete post | DELETE /posts/1 | 200 |

Each request checks status code and response time (under 2000 ms). All except DELETE also check the response fields.

**Result:** 14 of 14 tests passed, 0 errors, average response time 621 ms.

![Postman results](screenshots/postman-results.png)

## Load test
GET /posts with 10 users, 5 s ramp-up, 5 loops (50 requests).

| Average response time | Throughput | Error rate |
|---|---|---|
| __ ms | __ /sec | __ % |

![View Results Tree](screenshots/jmeter-results-tree.png)

![Summary Report](screenshots/jmeter-summary-report.png)

JSONPlaceholder simulates writes, so POST, PUT and DELETE don't change any data.
