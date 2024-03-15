## Endpoint: `/storedData`

This endpoint delivers a list of all known sensors stored in the MongoDB database.

### Purpose
This function is primarily intended for use when initializing the user interface component at the start of an experiment. Additionally, it can be utilized for refreshing the UI or handling errors that necessitate a restart of the frontend.

### Usage
```bash
GET /storedData
```

### Response
The response is a JSON array containing information about all known sensors.

### Example Request via Postman or other Tools 
```bash
GET https://localhost:8000/storedData
```

### Example Response
```json
[
    [
     
        {
            "_id": "65e6515983c7b2f105ca749b",
            "temperature": 200,
            "time": "200",
            "__v": 0
        },
       
        {
            "_id": "65e6515d55ac1d9d8eef16d1",
            "temperature": 20,
            "time": "20",
        },
        {
            "_id": "65e6515f55ac1d9d8eef16d2",
            "temperature": 20,
            "time": "20",
        },
        {
            "_id": "65e6516155ac1d9d8eef16d3",
            "temperature": 20,
            "time": "20",        },
   
        {
            "_id": "65e6516a83c7b2f105ca74a3",
            "temperature": 200,
            "time": "200",
            "__v": 0
        },
        {
            "_id": "65e6521283c7b2f105ca74ab",
            "temperature": 200,
            "time": "200",
            "__v": 0
        },
        
    ],
    [
 {
            "_id": "65e6515b55ac1d9d8eef16d0",
            "temperature": 20,
            "time": "20",
        },
],
    [
{
            "_id": "65f2d8b23ddfb319a3e56c76",
            "temperature": 200,
            "time": "200",
            "__v": 0
        }
],
    [],
    [],
    []
]
```

### Usage in UI
When mounting the UI component at the start of the experiment or when handling UI refreshes or errors that require a frontend restart, utilize this endpoint to fetch the necessary sensor data.

### Image Reference
![Sensor Image](https://github.com/EggiEl/SpiCy-BEXUS/assets/116878106/a09f3fda-50d2-49d3-abc0-431b924f79cc)
