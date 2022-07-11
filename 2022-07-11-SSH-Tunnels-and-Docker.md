### Background
Two machines: `10.31.5.15` and `10.31.70.57`

we have a ssh tunnel initiated from `10.31.70.57` to `10.31.5.15` with:
```
ssh -f -N -R 14000:localhost:8000 user@10.31.5.15
```

so that `10.31.5.15:14000`<=>`10.31.70.57:8000` we are trying to access the tunnel through a docker container inside `10.31.5.15`

docker-compose.yml on `10.31.5.15`:
```yaml
version: '3.8'
services:
  db:
    restart: always
    image: 'mongo'
    volumes:
      - '/data/db:/data/db'
    command: 'mongod'
  nginx:
    image: 'nginx'
    links:
      - db
    networks:
      arjnet:
        ipv4_address: 172.69.0.14
    extra_hosts:
      - "host.docker.internal:host-gateway"
    ports:
      - "127.0.0.1:1000:1000"
networks:
  arjnet:
    driver: bridge
    ipam:
      config:
        - subnet: 172.69.0.0/24
```

`nmap localhost` on `10.31.5.15` host shows that 14000 is open.
`nmap localhost` / `nmap host.docker.internal` in nginx container doesnt show 14000 is open

inside nginx container:
```
root@966a31f3c391:/# curl localhost:14000
curl: (7) Failed to connect to localhost port 14000: Connection refused
root@966a31f3c391:/# curl host.docker.internal:14000
curl: (7) Failed to connect to host.docker.internal port 14000: Connection refused
```

on host of nginx container:
```
root@966a31f3c391:/# curl localhost:14000
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8">
<title>Directory listing for /</title>
</head>
<body>
<h1>Directory listing for /</h1>
<hr>
<ul>
<li><a href=".bash_history">.bash_history</a></li>
<li><a href=".bash_logout">.bash_logout</a></li>
...
```

`curl localhost:14000` works with host networking, but host networking is not an option bc we want to use [links](https://docs.docker.com/compose/networking/#links).

### Diagram
![photo](https://user-images.githubusercontent.com/36345325/178301391-bba3ae51-2a47-4868-ad0a-646ba737782c.png)

### `docker-compose` files

