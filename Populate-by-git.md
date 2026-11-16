# Configuration

_Available since version 1.3.0_

## Repository Settings

- `consul.git.uri`: Git repository URI (e.g., `https://github.com/user/repo.git`) (**Required**)
- `consul.git.branch`: Branch to clone and track. Defaults to *main* (Optional)
- `consul.git.local-path`: Local directory path where the repository will be cloned. Defaults to */tmp* (Optional)
- `consul.git.ssl-verify`: Whether to verify the TLS certificate of the git server. Defaults to *true*. Set to *false*
  for a server with a self-signed certificate (Optional). The connection can then be intercepted, so prefer adding
  the certificate to the JVM trust store; a warning is logged at startup when the check is off. _Before 1.4.0 this
  property was read by nothing, so setting it had no effect_

## Authentication

A public repository needs none: leave all of the following unset and it is cloned anonymously (since 1.4.0, earlier
versions failed at startup with a `NullPointerException`).

For a private repository, use **one** of the following authentication methods:

### Token Authentication (Recommended)

- `consul.git.token`: Personal access token for authentication

### Basic Authentication

- `consul.git.username`: Username for basic authentication
- `consul.git.password`: Password for basic authentication

## File Import Settings

- `consul.git.files.root-path`: Path of the configuration directory within the repository. Defaults to the root of the
  repository (Optional)
- `consul.git.files.target`: Subdirectory of the root path used to override root configurations. Defaults to the root
  path itself, which means no override (Optional)
- `consul.git.files.format`: (YAML | JSON | PROPERTIES) Supported format of the files. Defaults to *YAML* (Optional)

See [Populate by files](Populate-by-files) for directory structure details. A file that is a symbolic link to something
outside of the cloned repository is ignored with a warning, since anyone who can push could otherwise publish a file of
the server (links that stay inside the repository are followed). _Since 1.4.0_

## Polling (Server Mode)

Polling allows the server to periodically check for repository changes and automatically update Consul.

- `consul.git.poll-enabled`: Whether to enable polling. Defaults to *false* (Optional)
- `consul.git.poll-interval`: Interval between polling attempts. Defaults to *5m* (Optional)

Polling is optional: a webhook or a call to `/git/force-pull` updates Consul whether or not polling is enabled. _Before
1.4.0 they only updated the local clone unless polling was enabled, and Consul stayed out of date until the next
restart._

## Webhook

Webhooks allow git providers to notify the server when changes are pushed, triggering an immediate update.

- `consul.git.webhook.type`: Git provider type (GITHUB | BITBUCKET | CUSTOM), in upper or lower case. Defaults to
  *GITHUB* (Optional; set it for `BITBUCKET` or `CUSTOM`). _Before 1.4.0 the default was not applied: with only a
  secret set there was no handler and every webhook got a 501_
- `consul.git.webhook.secret`: Secret key used to verify the signature of incoming webhooks (**Required** if using
  webhooks, unless `allow-unsigned` is set)
- `consul.git.webhook.allow-unsigned`: Accept webhooks without verifying their signature when no secret is configured.
  Defaults to *false*. Anyone who can reach the endpoint can then trigger a pull, so only use it on a trusted network
  (Optional)
- `consul.git.webhook.response-timeout`: How long a webhook request waits for the pull it triggers. Defaults to *8s*
  (Optional). See [Response codes](#response-codes)

Since 1.4.0 the server **refuses to start** when a webhook is configured without a secret (a blank value, for instance
from `${WEBHOOK_SECRET:}`, counts as missing) and `allow-unsigned` is not `true`. Earlier versions silently accepted
unsigned webhooks.

### Supported Providers

| Provider  | Type        | Event Header   | Signature Header    |
|-----------|-------------|----------------|---------------------|
| GitHub    | `GITHUB`    | X-GitHub-Event | X-Hub-Signature-256 |
| Bitbucket | `BITBUCKET` | X-Event-Key    | X-Hub-Signature     |
| Custom    | `CUSTOM`    | User-defined   | User-defined        |

A Bitbucket push can update several branches at once. The server pulls when the tracked branch is one of them (before
1.4.0 only the first branch of the push was looked at, so a push to `feature` and `main` could be missed).

### Custom Webhook Handler

For providers other than GitHub or Bitbucket, set `consul.git.webhook.type=CUSTOM` and provide your own
`WebhookPayloadHandler` bean:

```java
import com.frogdevelopment.consul.populate.git.endpoint.handlers.webhook.WebhookPayloadHandler;

@Singleton
public class GitLabWebhookPayloadHandler implements WebhookPayloadHandler {

    @Override
    public String getEventHeaderKey() {
        return "X-Gitlab-Event";
    }

    @Override
    public String getExpectedEventValue() {
        return "Push Hook";
    }

    @Override
    public String getSignatureHeaderKey() {
        return "X-Gitlab-Token";
    }

    @Override
    public Optional<String> extractBranchName(JsonNode payload) {
        var refNode = payload.get("ref");
        if (refNode == null || refNode.isNull()) {
            return Optional.empty();
        }
        return Optional.of(refNode.asText());
    }
}
```

If a push of your provider can carry several branches, also override `Set<String> extractBranchNames(JsonNode payload)`
(since 1.4.0). Its default wraps `extractBranchName`, so existing handlers keep working. The server pulls when the
tracked branch is among the returned names.

If `type=CUSTOM` is configured but no handler bean is provided, the webhook endpoint returns **501 Not Implemented**.

## Cleanup

- `consul.git.clean-up`: Whether to delete the cloned repository on shutdown. Defaults to *true* (Optional). The server
  stops polling and waits for the pull that is running before it deletes. _Before 1.4.0 the default was *false* and
  every start cloned into a new temporary directory, so each restart left a full clone (and an empty directory) behind_

# Management Endpoints

The server exposes management endpoints under `/git`:

| Endpoint           | Method | Description                              |
|--------------------|--------|------------------------------------------|
| `/git/force-pull`  | POST   | Manually trigger a pull and update       |
| `/git/webhook`     | POST   | Receive webhook events from git provider |
| `/git/toggle-poll` | POST   | Toggle polling on/off                    |
| `/git`             | GET    | Get current git status and summary       |

## How an update is applied

A pull is triggered by the polling schedule, a webhook or `/git/force-pull`. All of them behave the same way:

1. the remote is fetched and the local clone is reset (`git reset --hard`) to the configured branch of the remote, so
   a force-push or a rewritten history is followed cleanly and local changes in the clone are discarded;
2. if the checked-out commit is not the one last sent to Consul, Consul is populated;
3. pulls and populations run one at a time, so two triggers arriving together are never interleaved.

A population that failed (Consul down, an invalid file) is retried by the next pull, even if nothing changed in the
repository. The outcome of the last pull is shown by `GET /git`. A failure at startup is logged and does not prevent
polling from starting.

### Response codes

| Endpoint          | Code | Meaning                                                                        |
|-------------------|------|--------------------------------------------------------------------------------|
| `/git/force-pull` | 200  | The pull succeeded                                                             |
| `/git/force-pull` | 500  | The pull or the population failed (see the logs)                               |
| `/git/webhook`    | 202  | The event was accepted and the pull succeeded, or is still running (see below) |
| `/git/webhook`    | 500  | The pull or the population failed: the provider flags the delivery as failed   |
| `/git/webhook`    | 401  | The signature is missing or invalid                                            |
| `/git/webhook`    | 400  | The body is missing or is not valid JSON                                       |
| `/git/webhook`    | 204  | The event (such as GitHub's `ping`) or the branch is ignored on purpose        |
| `/git/webhook`    | 304  | No webhook is configured                                                       |
| `/git/webhook`    | 501  | No payload handler for the configured webhook type                             |

_Before 1.4.0, `/git/force-pull` and `/git/webhook` answered 200 and 202 even when the pull had failed._

A webhook request waits at most `consul.git.webhook.response-timeout` for its pull, because git providers give up after
about ten seconds and flag the delivery as failed. A pull that takes longer carries on and the request is answered
`202`; its outcome is then shown by `GET /git`. Within the delay a failed pull is answered `500`, so that the provider
can redeliver. Events that are ignored on purpose used to be answered `304`, which providers also show as failed
deliveries: since 1.4.0 they get `204`.

# Usage

## Server Mode with Polling

```yaml
services:
  consul-populate-server:
    image: frogdevelopment/consul-populate-server:{version}
    environment:
      CONSUL_HOST: consul
      CONSUL_PORT: 8500
      CONSUL_KV_PREFIX: config/frog/my_app
      CONSUL_GIT_URI: https://github.com/myorg/config-repo.git
      CONSUL_GIT_TOKEN: ${GIT_TOKEN}
      CONSUL_GIT_BRANCH: main
      CONSUL_GIT_FILES_FORMAT: YAML
      CONSUL_GIT_FILES_TARGET: dev
      CONSUL_GIT_FILES_ROOT_PATH: configurations
      CONSUL_GIT_POLL_ENABLED: true
      CONSUL_GIT_POLL_INTERVAL: 5m
```

## Server Mode with GitHub Webhook

```yaml
services:
  consul-populate-server:
    image: frogdevelopment/consul-populate-server:{version}
    ports:
      - "8080:8080"
    environment:
      CONSUL_HOST: consul
      CONSUL_PORT: 8500
      CONSUL_KV_PREFIX: config/frog/my_app
      CONSUL_GIT_URI: https://github.com/myorg/config-repo.git
      CONSUL_GIT_TOKEN: ${GIT_TOKEN}
      CONSUL_GIT_BRANCH: main
      CONSUL_GIT_FILES_FORMAT: YAML
      CONSUL_GIT_FILES_TARGET: dev
      CONSUL_GIT_FILES_ROOT_PATH: configurations
      CONSUL_GIT_WEBHOOK_TYPE: GITHUB
      CONSUL_GIT_WEBHOOK_SECRET: ${WEBHOOK_SECRET}
```

Configure your GitHub repository webhook to:

- **Payload URL**: `http://your-server:8080/git/webhook`
- **Content type**: `application/json`
- **Secret**: Same as `CONSUL_GIT_WEBHOOK_SECRET`
- **Events**: Just the push event

## CLI Mode (One-shot)

The CLI has no git mode: it reads files from a directory, and rejects every `--consul.git.*` option ("Unknown options").
For a CI/CD pipeline, check the repository out and import its directory with [Populate by files](Populate-by-files), for
instance:

```shell
git clone --depth 1 --branch main https://github.com/myorg/config-repo.git config-repo
java -jar consul-populate-cli-{version}.jar \
    --consul.host=localhost \
    --consul.port=8500 \
    --consul.kv.prefix=config/frog/my_app \
    --consul.files.format=YAML \
    --consul.files.target=dev \
    --consul.files.root-path=config-repo/configurations
```
