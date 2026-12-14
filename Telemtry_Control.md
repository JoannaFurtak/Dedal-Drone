# Overwiev
The project's goal was to achieve telemetry without buying additional equipment. 
Components:
* Express LRS RP4TD Nano Receiver with 3.6.4 firmware version
* RadioMaster Boxer 2.4 GHz RC controller 3.6.4 firmware version
How it works:
Radiomaster Boxer sends commands via MAVLink protocol. The Express LRS RP4TD Nano Receiver receives its data. The otput power is 100mW. MAVLINK is bi-directional protocol. The receiver is transmitting data to the additional Express LRS receiver, named Backpack. It has its own WIFI which transmits telemetry via WIFI to connected laptop. The data is now visible in Mission Planner. 

# Setup
First thing we had to do was to update the firmware on both devices. For that we used ExpressLRS Configurator. 
### 1. RadioMaster Boxer firmware update
In Express LRS Configurator we generated a file which t
### 2. Express LRS Receiver firmware update
In Express LRS Configurator we generated a firmware.bin file. Then we connected to the ExpressLRS RX network and flashed the firmware into the RP4TD Nano Receiver. 

After all that we needed to bind the devices. Binding enables seeing the devices by their own. 


- binding
- backpack enabling
- 



# Sources:
1. https://www.youtube.com/watch?v=HTaKspktHhk&t=197s
2. https://github.com/ArduPilot/ardupilot/tree/master/libraries/AP_HAL_ChibiOS/hwdef/CubeOrangePlus
3. https://devizone.pl/rssi-vs-lq-fpv/#Co_to_jest_LQ
4. https://radiomasterrc.com/pages/user-manuals?srsltid=AY6E96155bLQuQupGqqkdcIqR2unaeZ98hTQUAeBksGHM0rnWWPGW7pu
5. https://cdn.shopify.com/s/files/1/0701/8066/7584/files/BOXER_A1.9.pdf?v=1770617495
6. https://auth.altitudeangel.com/authentication/v3/login?ReturnUrl=%2Foauth%2Fv2%2Fauthorize%3Fclient_id%3DzHTnuEq0RAWoLy5thcvTtMdwX7r6et2L3MAhxv8a0%26redirect_uri%3Dhttps%253a%252f%252fauth.altitudeangel.com%252fauthorization%252fpoll_complete%26scope%3Dquery_mapdata%2Bquery_mapairdata%2Btalk_tower%2Bquery_userinfo%2Bmanage_flightreports%2Brequest_flightapprovals%2Bstrategic_crs%2Btactical_crs%2Bsurveillance_api%26response_type%3Dcode%26poll_id%3Dee58a2fa05d74460afe04a929e954b50&client_id=zHTnuEq0RAWoLy5thcvTtMdwX7r6et2L3MAhxv8a0&tid=default#/request-login
7. https://cube.onedrone.com/pl?gad_source=1&gad_campaignid=24433687577&gbraid=0AAAAADuRIu3x487PY_nMY3wccdEFSAszg&gclid=CjwKCAiA2-7YBhAJEiwAsJQcKW2uK0TFO_ZvibuVZlLLs1PfFJjzoHvhLdSpBe4yilXd0TgIedL5xBoC4hsQAvD_BwE
8. ska robotics preliminary report
9. https://ardupilot.org/plane/docs/common-serial-options.html
10. https://github.com/ExpressLRS/ExpressLRS-Configurator/releases
11. 
