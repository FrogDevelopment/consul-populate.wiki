# Description

Alternative to [git2consul](https://github.com/breser/git2consul) which is not maintained anymore.

Concept: give a tool to easily push content in Consul KV to be used as distributed configurations.

## Features

- Easy to configure
- Rapid execution
- Atomic transactions for data consistency (all-or-nothing updates). Consul limits a transaction to 64 operations and
  to a request body of 512 KiB, so a larger import is split in several transactions: each one is atomic, and the import
  stops at the first one that fails
- Multiple import sources: local files or git repository
- Server mode with polling and webhook support for continuous synchronization

## Import Methods

| Method                                 | Description                  | Use Case                             |
|----------------------------------------|------------------------------|--------------------------------------|
| [Populate by files](Populate-by-files) | Import from local filesystem | CI/CD pipelines, one-shot updates    |
| [Populate by git](Populate-by-git)     | Import from git repository   | Server mode with auto-sync, webhooks |

# Upgrading from 1.x

2.0.0 is the first release since 1.2.7: the versions in between (1.3.x, 1.4.x) were never published to Maven Central
or Docker Hub. What can break an existing setup:

- The Docker image runs as user `10001` instead of root. The files it reads must be readable by that user (for a
  Kubernetes volume, set `fsGroup` or make the files world-readable).
- An import where every file is empty now fails. Before, it deleted every key under the path.
- Two files that map to the same key, such as `a.yaml` and `a.yml`, now fail. Before, one silently replaced the other.
- A single value too large for a Consul transaction now fails the run before anything is written.
- Requests to Consul time out after 30 seconds. Before, there was no timeout. Set `consul.timeout=0` to keep it that
  way.

The keys under the path that are not in the source are still deleted by default; `consul.kv.prune=false` keeps them.

# Global Configurations

- `consul.uri`: Consul URI. (Will be taken over `host` and `port`)
- `consul.host`: Consul host. Defaults to *localhost*; ignored when `uri` is set (Optional)
- `consul.port`: Consul port. Defaults to *8500*; ignored when `uri` is set (Optional)
- `consul.secured`: Set whether Consul is secured. Defaults to *false* (Optional)
- `consul.acl-token`: ACL token needed to read and write in KV path. When present, will be sent in the
  `X-Consul-Token` header of the requests (Optional)
- `consul.dc`: Consul datacenter name. When present, will be added to requests using `?dc` query parameter (Optional)
- `consul.timeout`: Amount of time (in milliseconds) for requests. Defaults to *30000*; `0` disables the timeout
  (Optional). _Before 2.0.0 there was no timeout, so a Consul that stopped answering made the import hang_
- `consul.kv.prefix`: Prefix for the KV path where the configuration is stored. Defaults to *config* (Optional)
- `consul.kv.version`: Version of the configuration. When present, will be used in the KV path (Optional)
- `consul.kv.prune`: Whether to delete the keys under the KV path that are not in the imported data. Defaults to
  *true*; set it to *false* when other writers share the same prefix and only the imported keys must be touched
  (Optional). A run that deletes keys logs a warning with their number, and `--dry-run` lists them first. _Available
  since 2.0.0 (deleting was the only behaviour before)_
- `consul.kv.max-txn-bytes`: Maximum size, in bytes, of the request body of one Consul transaction. Defaults to
  *524288* (512 KiB), the `txn_max_req_len` of Consul, above which Consul answers 413 (Optional). Change it only
  together with the setting of your Consul agents. The size is measured on what is really sent. A single value that
  does not fit makes the run (and the `--dry-run`) fail before anything is written. _Available since 2.0.0: before, only
  the number of operations was counted, so a few large values failed in the middle of the import_

## When running the CLI jar

1. All arguments have to be passed in the format `--{property}` (for instance `--consul.acl-token`). Every property
   listed above can be passed this way; `--consul.uri` and `--consul.secured` are accepted since 2.0.0, and an unknown
   argument is rejected
2. All properties but sensitive are logged in INFO at start of execution
3. There is an additional argument `--dry-run` that validates the import without writing anything: Consul must be
   reachable, the files are read and parsed, the keys already in Consul are listed, and the resulting `SET` and
   `DELETE` operations are logged. A wrong path, an invalid file or an unreachable Consul makes it fail, so it can be
   used as a validation step in a pipeline. _Before 2.0.0 it returned without checking anything_
4. `--help` (or `-h`) lists every option with its default value, and works without any configuration. _Before 2.0.0
   it ended with a stack trace about a missing bean_

Points 2 and 3 can be used to debug.

### Exit codes

| Code | Meaning                                                                                         |
|------|-------------------------------------------------------------------------------------------------|
| 0    | The import succeeded (or the dry run found nothing wrong)                                       |
| 1    | The import failed: Consul unreachable or refusing access, missing directory, invalid file, ...  |
| 2    | Invalid command line, for example an unknown argument                                           |

A pipeline step fails on any non-zero code.

# About the KV name

If you need to use environment (Micronaut) or profile (Spring), you will have to name your KV according to the
format: `{key},{environment}` like explained in the following table

| Key path                       | Description                                                              |
|--------------------------------|--------------------------------------------------------------------------|
| /config/application            | Configuration shared by all applications                                 |
| /config/application,XXX        | Configuration shared by all applications for the XXX Environment/Profile |
| /config/[APPLICATION_NAME]     | Application-specific configuration, example /config/hello-world          |
| /config/[APPLICATION_NAME],XXX | Application-specific configuration for the XXX Environment/Profile       |

For more details,
read [Micronaut#HashiCorp Consul Support - Storing Configuration as Key/Value Pairs](https://docs.micronaut.io/latest/guide/#distributedConfigurationConsul)