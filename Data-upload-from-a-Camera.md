# Data upload from a Camera

For the Prism Datastore, time-series data of Counts and Tracking information of objects in a Camera view is expected to be structured in the format specified below.

## Upload format for Counts

| Name               | Format  | Description |
|--------------------|---------|-------------|
| camera_id          | string  | Unique identifier for Cameras |
| timestamp_list          | list  | List of ISO-8601 timestamps where a count was recorded |

```
{
 <camera_id> : <timestamp_list>,
 <camera_id> : <timestamp_list>,
 ...
 <camera_id> : <timestamp_list>
}
```

### Example Data Payload

```json
{
"1": ["2016-09-28T21:26:22Z", "2016-09-28T21:27:22Z", "2016-09-28T21:27:30Z"],
"12": ["2016-09-28T21:26:22Z", "2016-09-28T21:27:22Z"]
}
```

The above example is a count upload for 2 cameras with ids 1 and 12 respectively. 
For Camera with id 1, 3 counts with their corresponding timestamps when they were recorded.
For Camera with id 12, 2 counts with their corresponding timestamps when they were recorded.

## Upload format for Tracks

### Data Payload

| Name               | Format  | Description |
|--------------------|---------|-------------|
| camera_id          | string  | Unique identifier for Cameras |
| object_id          | string  | Unique identifier for an Object in a Camera view |
| avg_width          | float  | Width of object |
| avg_height          | float  | Height of object |
| started_at          | string  | ISO-8601 formatted  |
| locations  | list | List of dictionaries with x, y coordinates and the timestamp of when the object was recorded



```
<camera_id>: {     
        <object_id>: {         
                "avg_width": <float>, 
                "avg_height": <float>,
                "started_at': <ISO-8601 timestamp string>,
                "locations": [{
                    "x": <pixel coordinate in int>,
                    "y": <pixel coordinate in int>,
                    "timestamp": <ISO-8601 timestamp string>
                    }, {
                    "x": <pixel coordinate in int>,
                    "y": <pixel coordinate in int>,
                    "timestamp": <ISO-8601 timestamp string>
                }], 
             }
        }
}
```


```
"12": {     
        "1": {         
                "avg_width": 3.0, 
                "avg_height": 7.0,
                "started_at': 2016-09-28T21:27:22Z,
                "locations": [{
                    "x": 1000,
                    "y": 1000,
                    "timestamp": 2016-09-28T21:28:22Z
                    }, {
                    "x": 1500,
                    "y": 1000,
                    "timestamp": 2016-09-28T21:29:22Z
                }], 
             }
        }
}
```

The above example is a track upload for a camera with ids 12 respectively. 