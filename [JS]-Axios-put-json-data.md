**app.js**
```
const axios = require('axios');
const apiURL = 'http://192.168.10.1/apps/api';

async function payTicket(jsonData){
    const url = apiURL + '/kasir/parkir';
    const res = await axios.put(url, jsonData, {
        headers: {
            'content-type': 'application/json'
        }
    });

    return res.data;
}

let x = {};
x['kd_trx_parkir'] = "22041004094947";
x['plat_nomor'] = "n77hc";
x['kasir'] = "system";
x['stempel'] = 1;
x['kendaraan'] = "mobil";
let jsonData = JSON.stringify(x);

payTicket(jsonData).then( (result) => console.log(result));
```
run with: `node app.js`