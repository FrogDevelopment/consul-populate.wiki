# Example of Consul-Populate with Command Line

```shell
java -jar {path_to_archive}/consul-populate-1.0.0 \
    --consul.host=localhost \
    --consul.port=8500 \
    --consul.port=8500 \
    --consul.kv.prefix=frog \
    --consul.kv.version=1.2.3 \
    --consul.type=FILES \
    --consul.files.format=YAML \
    --consul.files.target=dev \
    --consul.files.root-path={path_to_resources_files}
```
