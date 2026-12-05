# nexa

A small Go implementation of a name-addressed service network. One process keeps a registry that maps `.nexa` names to `host:port`; a second process serves stored items; the clients ask the registry where a name lives, then talk to that server.

Everything is plain TCP with line-based text commands and HTTP-style status codes (`200`, `201`, `400`, `404`, `409`, `500`). No dependencies outside the Go standard library.

## Components

| Path | What it is | Default port |
| --- | --- | --- |
| `dns/dns_server.go` | The name registry: keeps `.nexa` records and answers `RESOLVE`, `REGISTER`, `UPDATE`, `DELETE`, `LIST`, `PING` | `1112` |
| `dns_client.go` | Command-line client for the registry | connects to `localhost:1112` |
| `server/server.go` | The storage server: `PING`, `FETCH`, `PUBLISH`, `LIST` over TCP | `1413` |
| `client/client.go` | Client for the storage server. Resolves a `*.nexa` name through the registry first, otherwise uses `localhost:1413` | - |

## Run it

Each file is its own `package main`, so they run as separate programs. Start the registry and the storage server, then use a client:

```bash
go run dns/dns_server.go
go run server/server.go
```

```bash
# register a name
go run dns_client.go REGISTER app.nexa 127.0.0.1 1413 web

# look it up
go run dns_client.go RESOLVE app.nexa

# talk to the storage server through its .nexa name
go run client/client.go FETCH app.nexa some-key
```

The registry starts with two records, `test.nexa` (`127.0.0.1:1412`) and `storage.nexa` (`127.0.0.1:1413`).

## Protocol

Registry: `COMMAND name [ip] [port] [service]`, one command per line, one response line back (`<code> <status> <body>`).

Storage server: `COMMAND target [body]`, one command per line. Responses end with an `---END---` marker after the status line.

## Status and limits

- Both servers keep everything in memory. Restarting the registry loses every registered name; restarting the storage server loses every published item.
- No persistence, no authentication, no TLS.
- No tests yet. This is a working sketch of the protocol, not a production service.
