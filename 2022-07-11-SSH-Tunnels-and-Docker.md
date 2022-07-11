### Background
Two machines: `10.31.5.15` and `10.31.86.143`

we have a ssh tunnel initiated from `10.31.86.143` to `10.31.5.15` with:
```
ssh -f -N -R 14000:localhost:8000 user@10.31.5.15
```

so that `10.31.5.15:14000`<=>`10.31.86.143:8000` we are trying to access the tunnel through a docker container inside `10.31.5.15`

`nmap localhost` on `10.31.5.15` shows that 14000 is open.

`nmap localhost` / `nmap host.docker.internal` in a docker container inside `10.31.5.15` doesnt show 14000 is open even with
```yml
extra_hosts:
  - "host.docker.internal:host-gateway"
```

`localhost:14000` is usable when container has host networking, but host networking is not an option bc it makes the container unreachable by the rest of the docker compose stack.

### Diagram
![photo](https://user-images.githubusercontent.com/36345325/178301391-bba3ae51-2a47-4868-ad0a-646ba737782c.png)

### `docker-compose` files

