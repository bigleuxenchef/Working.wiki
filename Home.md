Welcome to the Working wiki!

testing NATS.io
interesting github to install everything.
https://github.com/nats-io/node-nats-streaming

install go on osx

brew install go

Download and install the NATS Streaming Server
in my case 
```
>cd nats-streaming-server-v0.3.8-darwin-amd64
>./nats-streaming-server-v0.3.8
```

### tested monitoring 
```
>cd nats-streaming-server-v0.3.8-darwin-amd64 -m 8222
```
### Postman or curl

`http://localhost:8222/
```html
<html lang="en">
    <head>
        <link rel="shortcut icon" href="http://nats.io/img/favicon.ico">
        <style type="text/css">
      body { font-family: "Century Gothic", CenturyGothic, AppleGothic, sans-serif; font-size: 22; }
      a { margin-left: 32px; }
    </style>
    </head>
    <body>
        <img src="http://nats.io/img/logo.png" alt="NATS">
        <br/>
        <a href=/varz>varz</a>
        <br/>
        <a href=/connz>connz</a>
        <br/>
        <a href=/routez>routez</a>
        <br/>
        <a href=/subsz>subsz</a>
        <br/>
        <br/>
        <a href=http://nats.io/documentation/server/gnatsd-monitoring/>help</a>
</body>
</html>

```


`http://localhost:8222/varz 
```json
{
  "server_id": "1HfSQ31CL7vaWjmecj83vp",
  "version": "0.9.6",
  "go": "go1.7.4",
  "host": "0.0.0.0",
  "auth_required": false,
  "ssl_required": false,
  "tls_required": false,
  "tls_verify": false,
  "addr": "0.0.0.0",
  "max_connections": 65536,
  "ping_interval": 120000000000,
  "ping_max": 2,
  "http_host": "0.0.0.0",
  "http_port": 8222,
  "https_port": 0,
  "auth_timeout": 1,
  "max_control_line": 1024,
  "cluster": {
    "addr": "0.0.0.0",
    "cluster_port": 0,
    "auth_timeout": 1
  },
  "tls_timeout": 0.5,
  "port": 4222,
  "max_payload": 1048576,
  "start": "2017-03-09T16:52:10.907074663-05:00",
  "now": "2017-03-09T16:53:33.542852289-05:00",
  "uptime": "1m22s",
  "mem": 5746688,
  "cores": 4,
  "cpu": 0,
  "connections": 3,
  "total_connections": 16,
  "routes": 0,
  "remotes": 0,
  "in_msgs": 97,
  "out_msgs": 84,
  "in_bytes": 5069,
  "out_bytes": 5024,
  "slow_consumers": 0,
  "subscriptions": 10,
  "http_req_stats": {
    "/": 2,
    "/connz": 0,
    "/routez": 0,
    "/subsz": 0,
    "/varz": 2
  }
}

```


#Tested reload messages persisted 
javascript options `opts.setStartAtSequence(<sequence number>);
<sequence number> being the index of the last message received

#tested multi subscriber

#what about cluster



#Monitoring

```
bin/nats-top -s 192.168.0.10 -m 8222 -n 10 -k
```

