# admiral-sdk-go

Go client library for the [Admiral](https://admiral.io/?utm_source=github&utm_medium=referral&utm_campaign=admiral-sdk-go) API.

## Installation

```bash
go get go.admiral.io/sdk
```

## Usage

```go
package main

import (
	"context"
	"log"

	"go.admiral.io/sdk/client"
)

func main() {
	ctx := context.Background()

	// Create client
	c, err := client.New(ctx, client.Config{
		HostPort: "api.admiral.io:443",
		AuthToken: "your-token-here",
	})
	if err != nil {
		log.Fatal(err)
	}
	defer c.Close()

	// Access services via accessors
	// c.Agent().MethodName(ctx, req)
	// c.Job().MethodName(ctx, req)
	// c.AgentRuntime().MethodName(ctx, req)
	// c.ApiKey().MethodName(ctx, req)
	// c.ChangeSet().MethodName(ctx, req)
	// c.Credential().MethodName(ctx, req)
	// c.Environment().MethodName(ctx, req)
	// c.Healthcheck().MethodName(ctx, req)
	// c.History().MethodName(ctx, req)
	// c.Integration().MethodName(ctx, req)
	// c.Invitation().MethodName(ctx, req)
	// c.Organization().MethodName(ctx, req)
	// c.Project().MethodName(ctx, req)
	// c.Registry().MethodName(ctx, req)
	// c.Run().MethodName(ctx, req)
	// c.ServiceAccount().MethodName(ctx, req)
	// c.Issuer().MethodName(ctx, req)
	// c.Source().MethodName(ctx, req)
	// c.User().MethodName(ctx, req)
}
```

## Available Services

| Service | Accessor | Import |
|---------|----------|--------|
| AgentAPI | `Agent()` | `go.admiral.io/sdk/proto/admiral/api/agent/v1` |
| JobAPI | `Job()` | `go.admiral.io/sdk/proto/admiral/api/agent/v1` |
| AgentRuntimeAPI | `AgentRuntime()` | `go.admiral.io/sdk/proto/admiral/api/agent/v1` |
| ApiKeyAPI | `ApiKey()` | `go.admiral.io/sdk/proto/admiral/api/apikey/v1` |
| ChangeSetAPI | `ChangeSet()` | `go.admiral.io/sdk/proto/admiral/api/changeset/v1` |
| CredentialAPI | `Credential()` | `go.admiral.io/sdk/proto/admiral/api/credential/v1` |
| EnvironmentAPI | `Environment()` | `go.admiral.io/sdk/proto/admiral/api/environment/v1` |
| HealthcheckAPI | `Healthcheck()` | `go.admiral.io/sdk/proto/admiral/api/healthcheck/v1` |
| HistoryAPI | `History()` | `go.admiral.io/sdk/proto/admiral/api/history/v1` |
| IntegrationAPI | `Integration()` | `go.admiral.io/sdk/proto/admiral/api/integration/v1` |
| InvitationAPI | `Invitation()` | `go.admiral.io/sdk/proto/admiral/api/invitation/v1` |
| OrganizationAPI | `Organization()` | `go.admiral.io/sdk/proto/admiral/api/organization/v1` |
| ProjectAPI | `Project()` | `go.admiral.io/sdk/proto/admiral/api/project/v1` |
| RegistryAPI | `Registry()` | `go.admiral.io/sdk/proto/admiral/api/registry/v1` |
| RunAPI | `Run()` | `go.admiral.io/sdk/proto/admiral/api/run/v1` |
| ServiceAccountAPI | `ServiceAccount()` | `go.admiral.io/sdk/proto/admiral/api/serviceaccount/v1` |
| IssuerAPI | `Issuer()` | `go.admiral.io/sdk/proto/admiral/api/serviceaccount/v1` |
| SourceAPI | `Source()` | `go.admiral.io/sdk/proto/admiral/api/source/v1` |
| UserAPI | `User()` | `go.admiral.io/sdk/proto/admiral/api/user/v1` |

## Configuration

```go
import (
	"crypto/tls"
	"time"

	"go.admiral.io/sdk/client"
)

cfg := client.Config{
	// Required: Server address
	HostPort: "api.admiral.io:443",

	// Required: Admiral access token (PAT or SAT)
	AuthToken: os.Getenv("ADMIRAL_TOKEN"),

	// Optional: Connection options
	ConnectionOptions: client.ConnectionOptions{
		// Use insecure connection (no TLS) - default: false
		Insecure: false,

		// Connection timeout - default: 30s
		DialTimeout: 10 * time.Second,

		// Custom TLS configuration
		TLSConfig: &tls.Config{
			MinVersion: tls.VersionTLS12,
		},

		// Additional gRPC dial options
		DialOptions: []grpc.DialOption{},
	},

	// Optional: Custom logger (default: no-op logger)
	Logger: client.NewDefaultLogger(),
}

c, err := client.New(ctx, cfg)
```

## Token Validation

The client validates token format on creation (prefix, length, CRC32 checksum).
You can also validate explicitly:

```go
if err := c.ValidateToken(); err != nil {
	log.Fatal("Invalid token:", err)
}
```

A custom `TokenValidator` can be provided to override the default validation:

```go
cfg := client.Config{
	AuthToken:      os.Getenv("ADMIRAL_TOKEN"),
	TokenValidator: &myCustomValidator{},
}
```

## Version Information

```go
// Get library version
fmt.Println("Version:", client.Version())

// Get user agent string (useful for debugging)
fmt.Println("User-Agent:", client.ClientUserAgent())
```

## Requirements

- Go 1.26 or later

## Admiral

[Admiral](https://admiral.io/?utm_source=github&utm_medium=referral&utm_campaign=admiral-sdk-go) is a control plane for coordinating infrastructure and application delivery across environments. This repository is one of its
[open-source tools](https://github.com/admiral-io).

- [Documentation](https://admiral.io/docs?utm_source=github&utm_medium=referral&utm_campaign=admiral-sdk-go)
- A bug in this repository: [open an issue](https://github.com/admiral-io/admiral-sdk-go/issues/new/choose)
- Anything else about Admiral, or not sure where it goes: [admiral-community](https://github.com/admiral-io/admiral-community)
- A security vulnerability: email [security@admiral.io](mailto:security@admiral.io), never a public issue

## License

Apache-2.0 License - see [LICENSE](LICENSE.txt) for details.
