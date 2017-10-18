# Acceptance Test

| Test Scenario | Test Case     | Pre Condition | Post Condition | Test Steps    | Test Data     | Expected Result  | Actual Result |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ---------------- | --------------|
| Check location selection  |  Check response on entering a valid location  | -  | The selected location is saved in the system  | 1. Launch App 2. Enter location name 3. Select the desired location | Location name: Porto | The selected location is registered in the system, letting the user check its wheather and tidal stats. | TBD | 
| Check location selection  | Check response on entering invalid location name  | - | - | - | Location name: AAA | - | TBD | 
| Check location selection  | Check response if user is not connected to the internet  | - | - | - | - | System sends a message, requesting the user to connect to the internet | TBD |