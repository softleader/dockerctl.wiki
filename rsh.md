Basically, when you are opening a shell session of a Docker Swarm service, you have to do something like this:

```sh
# Find which node the container is running
@master: docker service ps SERVICE_NAME -f desired-state=running --no-trunc

# Get the ip of the node the container is running
@master: docker inspect NODE_NAME | grep Addr 

# Try to get to the node. Personally, I use ssh.
@master: ssh NODE_ADDR

# Execute 'docker exec'
@node: docker exec -it SERVICE_NAME.CONTAINER_ID COMMAND ARGS...
```

And now, It's a lot more simple by using `dockerctl rsh`:

```sh
# Boom!
@master: dockerctl rsh SERVICE_NAME COMMAND -- ARGS...
```

`dockerctl rsh` will open a nice prompt to ask you to choose if the replicas > 1:

```sh
@master: dockerctl rsh SERVICE_NAME COMMAND
Use the arrow keys to navigate: ↓ ↑ → ←  and / toggles search
Select one container to start a shell session?
  ▸ my-service.1	my-node-1
    my-service.2	my-node-2
```

Run `dockerctl rsh --help` for more information and usage example.
