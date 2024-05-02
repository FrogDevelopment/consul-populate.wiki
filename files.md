# Populate by files

Parameters:

- `consul.files.root-path`: path to root directory (**Required**)
- `consul.files.target`: subdirectory used to override root configurations (**Required**)
- `consul.files.format`: (YAML | JSON | PROPERTIES) Supported format of the files (**Required**)

## Usage

Using consul-populate-cli

```shell
fixme
```

## Directories structure

you will need to have:

- all bases configurations in the root of the configurations directory
- 1 subdirectory by environment, with **only** the configurations to override wit environment related values (usually
  url, credentials, ...)

### Example:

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

### Note:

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
