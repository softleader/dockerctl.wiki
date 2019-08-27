Basically, when you are opening a shell session of a Docker Swarm service, you have to do something like this:

```sh
# find which node the container is running
@master: docker service ps SERVICE_NAME -f desired-state=running --no-trunc

# get the ip of the node the container is running
@master: docker inspect NODE_NAME | grep Addr 

# try to connect to the node. Personally, I use ssh.
@master: ssh NODE_IP

# execute 'docker exec'
@node: docker exec -it SERVICE_NAME.CONTAINER_ID COMMAND ARGS...
```

But now, It's a lot more simple by using `dockerctl rsh`:

```sh
# boom!
@master: dockerctl rsh SERVICE_NAME -- COMMAND ARGS...
```

`dockerctl rsh` will open a nice prompt to ask you to choose if the replicas greater than one:

```sh
@master: dockerctl rsh SERVICE_NAME -- bash
Use the arrow keys to navigate: ↓ ↑ → ←  and / toggles search
Select one container to start a shell session?
  ▸ my-service.1	my-node-1
    my-service.2	my-node-2
```

Run `dockerctl rsh --help` for more information.
