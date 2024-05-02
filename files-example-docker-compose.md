# Example of Consul-Populate with Docker-compose

Given the docker-compose definition:
```
services:

  consul:
    image: hashicorp/consul:1.18.1
    hostname: consul
    ports:
      - "8500:8500"

  consul-populate:
    image: frogdevelopment/consul-populate:1.0.0
    environment:
      CONSUL_HOST: consul
      CONSUL_PORT: 8500
      CONSUL_KV_PREFIX: frog
      CONSUL_KV_VERSION: 1.2.3
      CONSUL_TYPE: FILES
      CONSUL_FILES_FORMAT: YAML
      CONSUL_FILES_TARGET: dev
      CONSUL_FILES_ROOT_PATH: /configurations
    volumes:
      - {path_to_resources_files}:/configurations:ro
```
with `{path_to_resources_files}` the directory where the configurations files are.

Each time you run the consul-populate service, it will fetch the data from `{path_to_resources_files}` and insert it into the consul instance KV
