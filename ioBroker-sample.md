## Objects
Define a new device (e.g. "EzoGateway") under userdata with 3 states for the measvalues.

### Sample
Device and state tree:
![ioBroker objects](https://raw.githubusercontent.com/100prznt/EzoGateway/master/docu/ioBrokerImplementation/objects.png)


State settings:
![ioBroker objects](https://raw.githubusercontent.com/100prznt/EzoGateway/master/docu/ioBrokerImplementation/state_detail.png)
 Set the type to `numeric` and add a `unit` attribute if needed.

## Script
Create a new script:
```
const url = 'http://<EzoGateway IP>/api/fetch';
const idTemp = '0_userdata.0.EzoGateway.Temperatur';
const idPH = '0_userdata.0.EzoGateway.pH_Wert';
const idRedox = '0_userdata.0.EzoGateway.Redox_Potential';
 

schedule('* * * * *', function() { //every minute
    request(url, function(error, response, result) {
        let obj = JSON.parse(result);
        setState(idTemp, obj['1'].Value, true);
        setState(idPH, obj['2'].Value, true);
        setState(idRedox, obj['3'].Value, true);
    });
});
```
Many thanks to [paul53](https://forum.iobroker.net/user/paul53), for posting the script in ioBroker fourm.
* [RE: EZOGateway; Watermonitoring](https://forum.iobroker.net/post/445967)

Script with axios.get(): __untested__
```
const url = 'http://<EzoGateway IP>/api/fetch';
const idTemp = '0_userdata.0.EzoGateway.Temperatur';
const idPH = '0_userdata.0.EzoGateway.pH_Wert';
const idRedox = '0_userdata.0.EzoGateway.Redox_Potential';
 

schedule('* * * * *', function() { //every minute
    try
    {
        let response = await axios.get(url);
        let obj = JSON.parse(response.data);
        setState(idTemp, obj['1'].Value, true);
        setState(idPH, obj['2'].Value, true);
        setState(idRedox, obj['3'].Value, true);
    }
    catch (error)
    {
        console.error('Error fetching data:', error);
    }
});
```


## Setup EzoGateway
Please note that the Cyclic Updater must be activated in the EzoGateway, otherwise the measured values would only be updated by trigger:
![Cyclic updater](https://raw.githubusercontent.com/100prznt/EzoGateway/master/docu/ioBrokerImplementation/cyclic_updater.png)