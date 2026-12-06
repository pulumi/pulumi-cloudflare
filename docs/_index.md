---
# *** WARNING: This file was auto-generated. Do not edit by hand unless you're certain you know what you are doing! ***
title: Cloudflare Provider
meta_desc: Provides an overview on how to configure the Pulumi Cloudflare provider.
layout: package
---

## Installation

The Cloudflare provider is available as a package in all Pulumi languages:

* JavaScript/TypeScript: [`@pulumi/cloudflare`](https://www.npmjs.com/package/@pulumi/cloudflare)
* Python: [`pulumi-cloudflare`](https://pypi.org/project/pulumi-cloudflare/)
* Go: [`github.com/pulumi/pulumi-cloudflare/sdk/v6/go/cloudflare`](https://github.com/pulumi/pulumi-cloudflare)
* .NET: [`Pulumi.Cloudflare`](https://www.nuget.org/packages/Pulumi.Cloudflare)
* Java: [`com.pulumi/cloudflare`](https://central.sonatype.com/artifact/com.pulumi/cloudflare)

## Overview

The Cloudflare provider is used to interact with resources supported by
Cloudflare. The provider needs to be configured with the proper credentials
before it can be used.
## Example Usage

```bash
pulumi config set --secret cloudflare:apiToken <cloudflare_api_token>
```

{{< chooser language "typescript,python,go,csharp,java,yaml,hcl" >}}
{{% choosable language typescript %}}
```typescript
import * as pulumi from "@pulumi/pulumi";
import * as cloudflare from "@pulumi/cloudflare";

// Create a DNS record
const www = new cloudflare.DnsRecord("www", {});
```

{{% /choosable %}}
{{% choosable language python %}}
```python
import pulumi
import pulumi_cloudflare as cloudflare

# Create a DNS record
www = cloudflare.DnsRecord("www")
```

{{% /choosable %}}
{{% choosable language csharp %}}
```csharp
using System.Collections.Generic;
using System.Linq;
using Pulumi;
using Cloudflare = Pulumi.Cloudflare;

return await Deployment.RunAsync(() =>
{
    // Create a DNS record
    var www = new Cloudflare.DnsRecord("www");

});

```

{{% /choosable %}}
{{% choosable language go %}}
```go
package main

import (
	"github.com/pulumi/pulumi-cloudflare/sdk/v6/go/cloudflare"
	"github.com/pulumi/pulumi/sdk/v3/go/pulumi"
)

func main() {
	pulumi.Run(func(ctx *pulumi.Context) error {
		// Create a DNS record
		_, err := cloudflare.NewDnsRecord(ctx, "www", nil)
		if err != nil {
			return err
		}
		return nil
	})
}
```

{{% /choosable %}}
{{% choosable language yaml %}}
```yaml
resources:
  # Create a DNS record
  www:
    type: cloudflare:DnsRecord
```

{{% /choosable %}}
{{% choosable language java %}}
```java
package generated_program;

import com.pulumi.Context;
import com.pulumi.Pulumi;
import com.pulumi.core.Output;
import com.pulumi.cloudflare.DnsRecord;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Map;
import java.io.File;
import java.nio.file.Files;
import java.nio.file.Paths;

public class App {
    public static void main(String[] args) {
        Pulumi.run(App::stack);
    }

    public static void stack(Context ctx) {
        // Create a DNS record
        var www = new DnsRecord("www");

    }
}
```

{{% /choosable %}}
{{% choosable language hcl %}}
```hcl
terraform {
  required_providers {
    cloudflare = {
      source = "pulumi/cloudflare"
    }
  }
}

# Create a DNS record
resource "cloudflare_dns_record" "www" {
  lifecycle {
    create_before_destroy = true
  }
}
```

{{% /choosable %}}
{{< /chooser >}}
## Request pacing and retries

The provider paces and retries its API requests by default, to help large plans
and applies stay within the [API rate limit](https://developers.cloudflare.com/fundamentals/api/reference/limits/)
of 1200 requests per 5 minutes per user. Provider aliases, other Pulumi
processes and other clients using the same token count against that limit too. With nothing configured it uses these
defaults, which are also the v4 provider's defaults:

|   Attribute   | Default |                             Meaning                             |
|---------------|---------|-----------------------------------------------------------------|
| `rps`         | `4`     | Requests per second, with a burst of one. `0` turns pacing off. |
| `retries`     | `4`     | Retries after the first attempt. `0` turns retries off.         |
| `minBackoff` | `1`     | First retry delay, in seconds.                                  |
| `maxBackoff` | `30`    | Longest retry delay, in seconds.                                |

```bash
pulumi config set --secret cloudflare:apiToken <cloudflare_api_token>
pulumi config set cloudflare:rps 2
pulumi config set cloudflare:retries 8
pulumi config set cloudflare:minBackoff 2
pulumi config set cloudflare:maxBackoff 60
```

Each attribute can also be set with an environment variable:
`CLOUDFLARE_V5_RPS`, `CLOUDFLARE_V5_RETRIES`, `CLOUDFLARE_V5_MIN_BACKOFF` and
`CLOUDFLARE_V5_MAX_BACKOFF`. A value in HCL takes precedence, including zero. A
variable is read only when its attribute is omitted or null, and then an empty
or malformed value is a configuration error. The v4 variables
(`CLOUDFLARE_RPS`, `CLOUDFLARE_RETRIES`, `CLOUDFLARE_MIN_BACKOFF` and
`CLOUDFLARE_MAX_BACKOFF`) are ignored. A value set in HCL must be known when
the provider is configured; an unknown value is an error rather than a fallback
to the environment or the default.

- `rps` is shared by every resource, function and retry in one provider
  instance. Provider aliases and separate Pulumi processes each have their
  own limiter, so lower `rps` when several of them share one API token. It does
  not change Pulumi's `-parallelism`.
- Retries apply to connection errors and to 408, 409, 429 and 5xx responses,
  and only when the request body can be replayed. An `x-should-retry: false`
  header from the API stops retries, and `x-should-retry: true` allows them for
  any status. `retries` can be at most 35, because the current SDK's
  backoff for connection errors overflows beyond that.
- When the API sends `Retry-After` or `Retry-After-Ms`, the provider waits as
  long as it asks, even beyond `maxBackoff`. A zero, negative or past value
  gets the normal backoff instead, and so does a value that isn't a finite
  number or is too large to wait for. The delay has no other upper limit, so a
  proxy or custom base URL that sends a very long one holds the request until
  the wait ends, the operation times out, or Pulumi is interrupted.
- Otherwise the delay starts at `minBackoff` seconds, doubles on each retry up
  to `maxBackoff`, and is shortened by up to a quarter at random so parallel
  retries spread out. Set both to `0` for immediate retries. If only one is
  set, the other keeps its default, and `minBackoff` must not exceed
  `maxBackoff`. Connection errors without a response use the SDK's own
  backoff, which starts at 0.5 seconds and is capped at 8, less up to a quarter
  as jitter.
- Waits count against a resource's operation timeout, where it has one, and stop when Pulumi is
  interrupted. That includes the wait for a turn under `rps`: when the turn
  would come after the timeout, the request fails at once with a
  `would exceed context deadline` error rather than at the timeout.
## Configuration Reference
### Optional

- `apiKey` (String, Sensitive) The API key for operations. Alternatively, can be configured using the `CLOUDFLARE_API_KEY` environment variable. API keys are [now considered legacy by Cloudflare](https://developers.cloudflare.com/fundamentals/api/get-started/keys/#limitations), API tokens should be used instead. Must provide only one of `apiKey`, `apiToken`, `apiUserServiceKey`.
- `apiToken` (String, Sensitive) The API Token for operations. Alternatively, can be configured using the `CLOUDFLARE_API_TOKEN` environment variable. Must provide only one of `apiKey`, `apiToken`, `apiUserServiceKey`.
- `apiUserServiceKey` (String, Sensitive) A special Cloudflare API key good for a restricted set of endpoints. Alternatively, can be configured using the `CLOUDFLARE_API_USER_SERVICE_KEY` environment variable. Must provide only one of `apiKey`, `apiToken`, `apiUserServiceKey`.
- `baseUrl` (String) Value to override the default HTTP client base URL. Alternatively, can be configured using the `baseUrl` environment variable.
- `email` (String) A registered Cloudflare email address. Alternatively, can be configured using the `CLOUDFLARE_EMAIL` environment variable. Required when using `apiKey`. Conflicts with `apiToken`.
- `maxBackoff` (Number) Maximum retry delay in whole seconds. Defaults to 30. Must be at least min_backoff. A `Retry-After` or `Retry-After-Ms` header from the API takes precedence and is not capped. Alternatively, can be configured using the `CLOUDFLARE_V5_MAX_BACKOFF` environment variable. Explicit configuration takes precedence. Legacy v4 request-policy environment variables are ignored.
- `minBackoff` (Number) Initial retry delay in whole seconds. Defaults to 1. The delay doubles on each retry up to max_backoff, less up to a quarter of it as jitter. A `Retry-After` or `Retry-After-Ms` header from the API takes precedence. Set both minBackoff and maxBackoff to 0 for immediate retries. Alternatively, can be configured using the `CLOUDFLARE_V5_MIN_BACKOFF` environment variable. Explicit configuration takes precedence. Legacy v4 request-policy environment variables are ignored.
- `retries` (Number) Maximum retries after the initial attempt (0 through 35) for connection errors and 408, 409, 429 and 5xx responses. Defaults to 4. Set to 0 to turn retries off. The upper bound prevents duration overflow in the current SDK's connection-error backoff. Alternatively, can be configured using the `CLOUDFLARE_V5_RETRIES` environment variable. Explicit configuration takes precedence. Legacy v4 request-policy environment variables are ignored.
- `rps` (Number) Requests per second, shared by every resource, function and retry in this provider instance, with a burst of one. Defaults to 4, which matches the API limit of 1200 requests per 5 minutes per user. Set to 0 to turn pacing off. Alternatively, can be configured using the `CLOUDFLARE_V5_RPS` environment variable. Explicit configuration takes precedence. Legacy v4 request-policy environment variables are ignored.
- `userAgentOperatorSuffix` (String) A value appended to the HTTP User Agent sent with every API call, used to identify the tool making the request. Defaults to `pulumi/<version>`. Set it to a value of your own to identify your traffic differently, or to the empty string to remove the Pulumi identifier entirely. Alternatively, can be configured using the `CLOUDFLARE_USER_AGENT_OPERATOR_SUFFIX` environment variable.