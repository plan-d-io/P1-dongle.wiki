The P1-dongle has a REStful API to access the most recent received data from the P1 port. 

## HTTP API
**Endpoint** `<dongle ip>/data`
**Supported methods** GET, 

### Viewing the data
A `GET` to the config endpoint returns all configured meter readings present in the meter telegram.

**Example output:**
```
[
    {
        "value": 125443.07,
        "unit": "kWh",
        "timestamp": 1291890620,
        "friendly_name": "Total energy consumed",
        "sensorId": "beta_meter.total_energy_consumed",
        "entity": "Beta meter",
        "metric": "GridElectricityImport",
        "metricKind": "cumulative"
    },
    {
        "value": 126052.26,
        "unit": "kWh",
        "timestamp": 1291890620,
        "friendly_name": "Total energy injected",
        "sensorId": "beta_meter.total_energy_injected",
        "entity": "Beta meter",
        "metric": "GridElectricityExport",
        "metricKind": "cumulative"
    }
]
```