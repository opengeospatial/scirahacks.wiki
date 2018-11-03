## Before you started 
- Learn more about [OGC SensorThings API](https://developers.sensorup.com/docs/) 
- Learn more about [SensorUp Smart Cities Start Kit](https://smartcities.sensorup.com)
- Learn more about [SensorUp SensorThings Chart Library](http://share.sensorup.com/)

## SensorThings Server
Each team can apply for more than one SensorThings Server, each server has both [SensorThings](https://developers.sensorup.com/docs/) and Stateless SensorThings. 

The server we set up for you will help you manage all your IoT data. So that you don't have to think about the operating system, the database, the data modal, etc. Just follow the OGC SensorThings API documentation, and you can easily manage your data. 

Example: 
* https://stlouis18-01318.sensorup.com/v1.0
* https://stlouis18-01318.sensorup.com/display/v1.0
* https://stlouis18-01318.sensorup.com/s

## Smart Cities Starter Kit
Each team can apply more than one starter kit, each kit has three sensors:
* Temperature
* Humidity
* Particulate matter (PM) 2.5 - for measuring air pollution

All the starter kits will be set up sending sensor data to a SensorThings server every 5mins. 

# Get started with visualization 
* [SensorThings API - Getting Started with Locations and Mapping](https://developers.sensoru.com/tutorials/map/)
* [SensorThings API - Getting Started with Graphs and Gauges](https://developers.sensoru.com/tutorials/chart/)

## Stateless SensorThings
Stateless SensorThings simplifies how you interact with an underlying SensorThings server. Goals include:

- **Make provisioning optional.** Write sensor data to SensorThings with a single request.
- **Make messages more readable**. Someone should know approximately what a message/request means just by looking at it.
- **Reduce the prominence of entity IDs (i.e., `@iot.id`).** They are opaque, semantically meaningless in isolation, and not stable between SensorThings instances due to their system-generated nature. For example, writing to `Datastreams(5)/Observations` does not have meaning on its own, and will mean completely different things on different servers.  
- **Make entity creation somewhat declarative.** Associated entities are retrieved if they exist, and are created otherwise ("get or create"). This reduces the complexity of provisioning entities.
- **Provide general support for "Observation Sets"**. These are Observations that are part of different Datastreams, but that are associated by virtue of being reported at essentially the same time.

## Endpoints

Stateless SensorThings has two endpoints:
- `POST` to `/s/Observations`
- `POST` to `/s/Datastreams`

Writing to the Observations endpoint is the easiest way to get started, allowing you to add readings to SensorThings without any provisioning at all. However, it requires you to include the full context of the Observation for every reading. This can result in an unnecessarily large message size.

Writing to the Datastreams endpoint first allows you to easily provision your Datastream (and associated entities), and to include all the necessary context just once. Then, you can write to the Observations endpoint with just the identifying context, along with the reading itself.

## Observation Examples

All of these examples are `POST` requests to the `/s/Observations` endpoint.

So, for example, sending a request to the demo Stateless SensorThings service would be to the following URL.  
`https://stateless-demo-service.sensorup.com/s/Observations`

### Basic Temperature Reading
```javascript
{
  "result": 22,
  "Datastream": {
    "ObservedProperty": "temperature",
    "Sensor": "temperature-sensor",
    "Thing": "Station A"
  }
}
```
This request does the following:
1. Check if there is a `Datastream` with an `ObservedProperty` with `name` equal to "temperature", a `Sensor` with a `name` equal to "temperature-sensor" and a `Thing` with `name` equal to "Station A".  
(a) If such a `Datastream` exists, get it.   
(b) If such `Datastream` does not exist, then get or create ("acquire") its necessary dependencies (i.e., `Thing`, `ObservedProperty` and `Sensor`). Then, create a `Datastream` that is associated with the acquired dependencies.

2. Create an `Observation` with the given `result`, and associated with the acquired `Datastream`.

### Observation Sets
```javascript
{
  "common": {
    "phenomenonTime": "2010-06-25T00:00:00Z",
    "Datastream": {
      "Thing": "Building A",
      "Sensor": "N/A"
    }
  },
  "Observations": [
    {
      "result": 30,
      "Datastream": {
        "ObservedProperty": "temperature"
      }
    },
    {
      "result": 80,
      "Datastream": {
        "ObservedProperty": "humidity"
      }
    },
    {
      "result": 7,
      "Datastream": {
        "ObservedProperty": "pm25"
      }
    }
  ]
}
```
This request does the following:
1. Creates or gets the `Datastream` specified in the `common` property by following the steps from the [Basic Temperature Reading](#basic-temperature-reading) section, step 1.
2. Merge the properties in `common` into each of the `Observations`.
3. Create each `Observation` as was done in [Basic Temperature Reading](#basic-temperature-reading) section, step 2.

Note that each `Observation` will have the exact same `phenomenonTime`, as specified in `common`. If the `phenomenonTime` were omitted, then each of the `Observations` would still be assigned the exact same `phenomenonTime`&mdash;which would be the current system time according to the Stateless SensorThings server.

### Other Examples

Here are some other sample payloads that could be sent to `/s/Observations`.

With `unitOfMeasurement`
```javascript
{
  "result": 28,
  "Datastream": {
    "unitOfMeasurement": {
      "symbol": "degC"
    },
    "ObservedProperty": "temperature",
    "Sensor": "temperature-sensor",
    "Thing": "Station A2"
  }
}
```

With `Location`
```javascript
{
  "result": 23,
  "Datastream": {
    "unitOfMeasurement": {
      "symbol": "degC"
    },
    "ObservedProperty": "temperature",
    "Sensor": "temperature-sensor",
    "Thing": {
      "name": "Station A3",
      "Locations": [{
        "name": "Location of Station A3",
        "location": {
          "type": "Point",
          "coordinates": [ -114, 51 ]
        }
      }]
    }
  }
}
```

With `FeatureOfInterest`
```javascript
{
  "result": 25,
  "Datastream": {
    "unitOfMeasurement": {
      "symbol": "degC"
    },
    "ObservedProperty": "temperature",
    "Sensor": "temperature-sensor",
    "Thing": "Station A5"
  },
  "FeatureOfInterest": {
    "feature": {
      "type": "Point",
      "coordinates": [ -114, 51 ]
    }
  }
}
```

With `observationType` (when unspecified, default value is `http://www.opengis.net/def/observationType/OGC-OM/2.0/OM_Measurement`)
```javascript
{
  "result": 3,
  "Datastream": {
    "observationType": "http://www.opengis.net/def/observationType/OGC-OM/2.0/OM_CountObservation",
    "ObservedProperty": "vehicle-ingress",
    "Sensor": "vehicle-ingress-sensor",
    "Thing": "Checkpoint A"
  }
}
```

## Datastream Examples

All of these examples are `POST` requests to the `/s/Datastreams` endpoint.

So, for example, sending a request to the demo Stateless SensorThings service would be to the following URL.  
`https://stateless-demo-service.sensorup.com/s/Datastreams`

### Basic Temperature Datastream
```javascript
{
  "ObservedProperty": "temperature",
  "Sensor": "temperature-sensor",
  "Thing": "Station A"
}
```
This request follows the same steps as [Basic Temperature Reading](#basic-temperature-reading), but skips step 2.


### Datastream Sets
```javascript
{
  "common": {
    "Thing": "Building A",
    "Sensor": "N/A"
  },
  "Datastreams": [
    {
      "ObservedProperty": "temperature"
    },
    {
      "ObservedProperty": "humidity"
    },
    {
      "ObservedProperty": "pm25"
    }
  ]
}
```
This request does the following:
1. Creates or gets the `Thing` and `Sensor` specified in the `common` property.
2. Merge the properties in `common` into each of the `Datastreams`.
3. Create each `Datastream` from `Datastreams`.

### Two-step example

This two-step example shows how you can provision the system with more context (via `/s/Datastreams`), while still keeping each sensor reading message small (via `/s/Observations`). 

First, provision the Datastream by sending the following to `/s/Datastreams`.

```javascript
{
  "observationType": "http://www.opengis.net/def/observationType/OGC-OM/2.0/OM_Measurement",
  "unitOfMeasurement": {
    "symbol": "degC",
    "name": "degrees Celsius"
  },
  "ObservedProperty": {
    "name": "air-temperature",
    "description": "Temperature of the air surrounding the sensor"
  },
  "Sensor": {
    "name": "temperature-sensor",
    "description": "High precision temperature sensor"
  },
  "Thing": {
    "name": "Station A100",
    "description": "Weather station",
    "properties": {
      "city": "Calgary"
    }
  }
}
```

Then, send Observations with just the necessary (i.e., identifying) context to `/s/Observations`.

```javascript
{
  "result": 10.3,
  "Datastream": {
    "Thing": "Station A100",
    "ObservedProperty": "air-temperature"
  }
}
```
