> Retired: use [LyreSDK](../LyreSDK/README.md). All active first-party Go consumers have migrated. This checkout is retained for history; it is not a dependency of LyreSDK or current consumers.

# liblyre-svc

`liblyre-svc` is the Go SDK for building a Lyre service or provider. It owns
the service WebSocket connection, service authentication, heartbeats,
reconnection, request dispatch, correlated responses, and capability calls.
Users, sessions, organizations, publisher keys, contracts, and authorization
remain Lyre Server resources.

## Installation

Run `go get github.com/LyrinoxTechnologies/liblyre-svc` and then `go test ./...`.

## Minimal Service

Create `lyresvc.Config` with required `ServiceID`, `Secret`, and `ServerURL`.
`ServiceType` defaults to `backend`, `ServiceName` to the ID, and the
heartbeat to 30 seconds. List private handler names in `Endpoints`, register
each with `Handle`, call `Connect`, then run the blocking `Run` loop.

```go
svc, err := liblyresvc.New(liblyresvc.Config{
    ServiceID: "example-service", ServiceName: "Example Service",
    ServiceType: "backend", Secret: secret,
    ServerURL: "wss://lyre.example/ws", Endpoints: []string{"echo"},
})
if err != nil { log.Fatal(err) }
svc.Handle("echo", func(req *liblyresvc.Request) *liblyresvc.Response {
    return req.Success(req.Payload)
})
if err := svc.Connect(); err != nil { log.Fatal(err) }
defer svc.Close()
log.Fatal(svc.Run())
```

## Publisher Proof

Set `PublisherUserID` and either `PublisherPrivateKey` or
`PublisherPrivateKeyFile` when registration/public publication requires it.
The private key must match the public key uploaded for that Lyre user. Standard
locations are `~/.lyre/publishing_key` on Unix-like systems and
`%USERPROFILE%\\.lyre\\publishing_key` on Windows. Expand `~` in application
code before assigning the path. Current pre-launch policy permits public
publication only for authorized Lyrinox Technologies organization members.

## Publishing a Provider

Contracts must exist before providers publish. `Capability` maps a public
family/version to a private handler endpoint and declares provider metadata.
Set `Name`, `SupportedVersions`, `ProviderID`, `ProviderCapabilityID`,
`Endpoint`, schemas, and `Metadata`; the endpoint must be in `Endpoints` and
have a registered handler. Lyre validates identity, schemas, supported
versions, endpoint ownership, organization ownership, and contract-required
metadata. Extensions are bounded declarative mappings, not executable code.

## Calling Capabilities

The message loop must be active to receive results. Use
`CallCapability("lyre.encrypt", payload, timeout)` for public routing,
`CallCapabilityVersion` to pin a contract, `CallProviderCapability` to pin a
provider implementation, `CallProviderCapabilityVersion` to pin both, and
`CallProviderExtension` for an explicit provider extension. All calls still
travel through Lyre; provider-pinned calls are not direct connections.

## Handlers and Principals

`Request` contains `MessageID`, source service/user IDs, authoritative
`Principal`, private `Endpoint`, decoded `Payload`, and `RawPayload`. Use
`Principal` as the identity source rather than caller-supplied fields; its
`Type` distinguishes user and agent callers. Return `Success`, `Error`, or
`Errorf`. `Handle("*", handler)` handles unmatched endpoints.

## Lifecycle

`Connect` makes one attempt; `Run` blocks on the message loop; `Close` shuts
down. `RunPersistent(ctx)` reconnects through outages using the default schedule
of 5, 10, 20, 40, 80, 160 minutes, then 24 hours repeatedly. Configuration
also supports `Description`, `HeartbeatInterval`, `ReconnectDelay`,
`ReconnectSchedule`, `Logger`, software version, metadata, and extensions.

Use `wss://` in production, generate unique service secrets, protect the
publishing key, enforce contract limits in handlers, and never use capability
endpoints for identity, sessions, credentials, MFA, or administration.

## Tests

Run `go test ./...` and `go test -race ./...`. `service_test.go` and
`payloads_test.go` cover SDK/wire behavior; `capability_e2e_test.go` covers
capability calls against a running endpoint.
