Open a remote shell session to a container inside swarm service

```sh
$ dockerctl rsh SERVICE_ID -- COMMAND ARGS...
```

## Example

```sh
$ dockerctl rsh SERVICE_ID -- bash
$ dockerctl rsh SERVICE_ID -- curl localhost:8080/actuator/health
```

## Usage

``` sh
dockerctl rsh [flags]
```

#### Flags

- `-f, --force` - force to evict the node cache
- `-h, --help` - help for rsh

### Global Flags

- `-v, --verbose` - enable verbose output
