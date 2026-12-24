# GameAuth

A Dropwizard 2.0.18 REST service with basic authentication and in-memory user data.

## Start the application

1. Run `mvn clean install` to build the application.
2. Start it with `java -jar target/gameauth-0.0.1-SNAPSHOT.jar server config.yml`.
3. Open `http://localhost:8080/gameusers` and sign in with one of the demo accounts in `GameAuthenticator.java`. The root address has no page of its own.

## Health check

Dropwizard serves the health check at `http://localhost:8081/healthcheck`. The check calls `/gameusers` without credentials, so it is expected to report unhealthy until it is given a login.

## Endpoints

| Method | Path | Access |
| --- | --- | --- |
| `GET` | `/gameusers` | Any signed-in user |
| `GET` | `/gameusers/{id}` | `USER` role |
| `POST` | `/gameusers` | `USER` role; replaces an existing user only |
| `PUT` | `/gameusers/{id}` | No authentication |
| `DELETE` | `/gameusers/{id}` | No authentication |
| `GET` | `/status` | No authentication |

See the [repository README](../../README.md) for the known limitations.
