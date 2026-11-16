# Configuration

- `consul.files.root-path`: path to root directory (**Required**)
- `consul.files.target`: subdirectory used to override root configurations (**Required**)
- `consul.files.format`: (YAML | JSON | PROPERTIES) Supported format of the files. Defaults to *YAML* (Optional)

# Rules for the files

- A YAML or JSON file must be a mapping (an object) at its top level. Otherwise the import fails and names the file; so
  does a syntax error.
- An empty file is skipped with a warning, for every format. If **every** file is empty the import fails, instead of
  deleting everything under the KV path.
- The extension is not part of the key: `application.yaml` and `application.yml` in the same directory both give
  `application`, which fails the import and names both files.
- Symbolic links are followed, so a Kubernetes ConfigMap or Secret mounted as the configuration directory works. (In
  [git mode](Populate-by-git) the files must really be inside the repository.)
- A value is sent to Consul once encoded (base64, a third larger): a single value of more than about 390 000 bytes
  (UTF-8) does not fit in a Consul transaction, and fails the import before anything is written. See
  `consul.kv.max-txn-bytes`.

_Since 2.0.0. Before, a top-level list gave a bare `ClassCastException`, an empty JSON file failed the whole run while
an empty YAML file was skipped, and two files with the same name apart from the extension silently replaced each other._

# Directories structure

You need to have:

- all base configurations in the root of the configurations directory
- 1 subdirectory by environment, with **only** the configurations to override with environment related values (usually url, table name, ... all those values that change between environments)

## Example

Given we have a very classic platform with

- orders-services => need configurations to postgres and rabbitmq
- products-services => need configurations to couchbase and rabbitmq
- users-services => need configurations to postgres

you will have this structure:

```
.
└── path_to_configuration
    ├── dev
    │   ├── application,couchbase.yaml 
    │   ├── application,postgres.yaml 
    │   ├── application,rabbitmq.yaml 
    │   └── orders-services.yaml
    ├── stg
    │   ├── application,couchbase.yaml 
    │   ├── application,postgres.yaml 
    │   ├── application,rabbitmq.yaml 
    │   └── products-services.yaml    
    ├── qa
    │   ├── application,couchbase.yaml 
    │   ├── application,postgres.yaml 
    │   └── application,rabbitmq.yaml 
    ├── prod
    │   ├── application,couchbase.yaml 
    │   ├── application,postgres.yaml 
    │   ├── application,rabbitmq.yaml 
    │   └── users-services.yaml
    ├── application.yaml
    ├── application,couchbase.yaml
    ├── application,postgres.yaml
    ├── application,rabbitmq.yaml
    ├── orders-services.yaml
    ├── products-services.yaml
    └── users-services.yaml
```

### Note

You will need to define the `postgres`, `rabbitmq` and `couchbase` as environment (Micronaut) or profile (Spring)

```java
public class MyApplication {

    public static void main(final String[] args) {
        Micronaut.build(args)
                .mainClass(MyApplication.class)
                .environments("rabbitmq", "postgres")
                .start();
    }
}
```

# Usage

**Artifacts:**

- [consul-populate-cli jar](https://mvnrepository.com/artifact/com.frog-development.consul-populate/consul-populate-cli)
- [consul-populate Docker image](https://hub.docker.com/r/frogdevelopment/consul-populate/tags)

Replace `{version}` in the examples below with the desired version from the links above.

## with Command Line

```shell
java -jar {path_to_archive}/consul-populate-cli-{version}.jar \
    --consul.host=localhost \
    --consul.port=8500 \
    --consul.kv.prefix=config/frog/my_app \
    --consul.kv.version=1.2.3 \
    --consul.files.format=YAML \
    --consul.files.target=dev \
    --consul.files.root-path={path_to_configuration}
```

### Validate without writing

Add `--dry-run` to check a configuration directory, for instance in a pull request pipeline. Nothing is written to
Consul, but everything else runs: Consul must be reachable and the files are read and parsed. The planned operations
are logged:

```
Dry run, nothing is written to Consul: 3 key(s) to set, 1 key(s) to delete, in 1 transaction(s)
  SET    config/frog/my_app/1.2.3/application
  SET    config/frog/my_app/1.2.3/application,postgres
  SET    config/frog/my_app/1.2.3/orders-services
  DELETE config/frog/my_app/1.2.3/users-services
```

The command exits with a non-zero code when something is wrong (see the exit codes in [Home](Home)).

## with Docker Compose

```yaml
services:
  consul-populate:
    image: frogdevelopment/consul-populate:{version}
    environment:
      CONSUL_HOST: consul
      CONSUL_PORT: 8500
      CONSUL_KV_PREFIX: config/frog/my_app
      CONSUL_KV_VERSION: 1.2.3
      CONSUL_FILES_FORMAT: YAML
      CONSUL_FILES_TARGET: dev
      CONSUL_FILES_ROOT_PATH: /configurations
    volumes:
      - {path_to_configuration}:/configurations:ro
```
See full docker-compose file in [consul-populate/consul-populate-cli/docker-compose.yaml](https://github.com/FrogDevelopment/consul-populate/blob/main/consul-populate-cli/docker-compose.yaml)

## with Kubernetes Job
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: consul-populate
spec:
  template:
    spec:
      automountServiceAccountToken: false
      containers:
        - name: consul-populate
          image: frogdevelopment/consul-populate:{version}
          args:
            - "--consul.host=consul-svc"
            - "--consul.port=8500"
            - "--consul.kv.prefix=frog"
            - "--consul.kv.version=1.2.3"
            - "--consul.files.format=YAML"
            - "--consul.files.target=dev"
            - "--consul.files.root-path=/configurations"
          imagePullPolicy: Always
          volumeMounts:
          - mountPath: /configurations
            name: configurations
      restartPolicy: Never
      volumes:
        - name: configurations
          persistentVolumeClaim:
            claimName: configurations-pvc
            readOnly: true
  backoffLimit: 3
```
See full manifest file in [consul-populate/consul-populate-cli/minikube-manifest.yaml](https://github.com/FrogDevelopment/consul-populate/blob/main/consul-populate-cli/minikube-manifest.yaml)
