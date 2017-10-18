# Acceptance Test

| Test Scenario | Test Case     | Preconditions | Postconditions | Test Steps    | Test Data     | Expected Result  | Actual Result |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ---------------- | --------------|
| Check location selection  |  Check response on entering a valid location  | -  | The selected location is saved in the system  | 1. Launch App 2. Enter location name 3. Select the desired location | Location name: Porto | The selected location is registered in the system, letting the user check its weather and tidal stats. | TBD | 
| Check location selection  | Check response on entering invalid location name  | - | - | 1. Launch App 2. Enter invalid location name | Location name: AAA | System doesn't display any related locations | TBD | 
| Check location selection  | Check response if user is not connected to the internet  | - | - | 1. Launch App | - | System sends a message, requesting the user to connect to the internet | TBD |