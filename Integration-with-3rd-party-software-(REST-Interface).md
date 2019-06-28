The remoteSwitch webserver provides a REST interface which can be used by third party applications to interact with all of remoteSwitch's devices. This page provides information about the associated REST endpoints and the JSON messages. As an example we will use [httpie](https://httpie.org/) or [CURL](https://en.wikipedia.org/wiki/CURL) to make the HTTP REST calls from the command line. For integrating remoteSwitch with your application you would make these HTTP calls with an HTTP library provided by your programing language.

## Prerequesits
1. NATS broker needs to be up & running

let's assume you run the nats-server (previously gnatsd) on your local machine

`$ nats-server`

2. Start a remoteSwitch instance. For the sake of simplicity, we'll use a Dummy Switch as per default [configuration file](https://github.com/dh1tw/remoteSwitch/blob/master/.remoteSwitch.toml).

`$ ./remoteSwitch server nats --config=.remoteSwitch.toml`

3. Now we start another remoteSwitch instance using one of the provided [example configuration files](https://github.com/dh1tw/remoteSwitch/tree/master/examples) (although not strictly necessary)

`$ ./remoteAudio server nats --config=./examples/vertical_array_dummy_switch.toml`

4. Start a remoteSwitch webserver

`$ ./remoteAudio web`

## API versioning

There are two ways to communicate with remoteSwitch's REST API. You can call the api with or without a version number. In case on version number is provided, the call will be redirected to the default api version. By today the result will be the same since only version 1.0 of the API is implemented, however this might change in the future when new functionality is added.

### API versioning Example

Call without version number

```
$ curl localhost:7010/api/switches
```

Calls with version number (using 1.0):

```
$ curl localhost:7010/api/v1.0/switches
```

# API Description
## Get a list of all available switches

**Endpoint:** `/api/switches`

**Method:** GET

```
$ curl localhost:7010/api/switches
{
  "6x2 Bandswitch": {
    "name": "6x2 Bandswitch",
    "index": 1,
    "ports": [
      {
        "name": "A",
        "index": 1,
        "terminals": [
          {
            "name": "160m",
            "index": 1
          },
          {
            "name": "80m",
            "index": 2
          },
          {
            "name": "40m",
            "index": 3
          },
          {
            "name": "20m",
            "index": 4
          },
          {
            "name": "15m",
            "index": 5
          },
          {
            "name": "10m",
            "index": 6
          }
        ]
      },
      {
        "name": "B",
        "index": 2,
        "terminals": [
          {
            "name": "160m",
            "index": 1
          },
          {
            "name": "80m",
            "index": 2
          },
          {
            "name": "40m",
            "index": 3
          },
          {
            "name": "20m",
            "index": 4
          },
          {
            "name": "15m",
            "index": 5
          },
          {
            "name": "10m",
            "index": 6
          }
        ]
      }
    ]
  },
  "80m 2el Array": {
    "name": "80m 2el Array",
    "index": 3,
    "ports": [
      {
        "name": "A",
        "terminals": [
          {
            "name": "NA",
            "index": 1
          },
          {
            "name": "Omni",
            "index": 2
          },
          {
            "name": "EU",
            "index": 3
          }
        ]
      }
    ]
  }
}
```

## Get data of a particular switch

**Endpoint:** `/api/switch/{switch name}`

**Method:** GET

```
$ curl "localhost:7010/api/switch/80m%202el%20Array"
{
  "name": "80m 2el Array",
  "index": 3,
  "ports": [
    {
      "name": "A",
      "terminals": [
        {
          "name": "NA",
          "index": 1
        },
        {
          "name": "Omni",
          "index": 2
        },
        {
          "name": "EU",
          "index": 3
        }
      ]
    }
  ]
}

```

## Get or set a port of a switch

**Endpoint:** `/api/switch/{switch name}/port/{port name}`

**Method:** GET, PUT

This is useful if the switch allows several terminals to be set at the same time. In our example, both switches only allow one terminal per port to be active at any time. Let's activate terminals "Omni" on Port A of the 80m 2el Array. For clarity, we save the JSON request first into the file `port_req.json` and then write it into httpie.

JSON Request (`port_req.json`)
```
{"name": "A",
 "terminals": [{
     "name": "Omni",
     "state": true
 }]
}
```

```
$ http PUT localhost:7010/api/switch/80m%202el%20Array/port/A < port_req.json

HTTP/1.1 200 OK
Content-Length: 0
Content-Type: application/json; charset=UTF-8
Date: Fri, 28 Jun 2019 15:01:37 GMT
```

## Set / Get the state of a single terminal

**Endpoint:** `/api/switch/{switch name}/port/{port name}/terminal/{terminal name}`

**Method:** GET, PUT

Let's activate the "NA" terminal on the 80m 2el Array.

```
curl -X PUT -d "{\"name\":\"NA\", \"state\":true}" "localhost:7010/api/switch/80m%202el%20Array/port/A/terminal/NA"
```