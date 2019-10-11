Get plain live data from the sensor.

### URL
/api/sensor/<Sensor ID>/live

#### Sensor IDs
| ID | Sensor          |
|:---|:----------------|
| 1  | Temperature     |
| 2  | pH|             |
| 3  | Redox potential |

### Method
`GET`
  
### URL Params
None

### Data Params
None

### Success Response

#### Code
`200 OK`

#### Content 
```javascript
{
  "measValue": 23.175
}
```
 
### Error Response
None