# Welcome to the energy-hub wiki!
The Energy Hub is a simple solution for home to check energy consumption.

This project aims to have the following features:
* Manage Devices that can send measurements of energy.
* Display relevant information on engergy consumption in realtime.
* Persist mesurements to work on that data.

## Hardware Setup

### Pzem004 and Sonoff Basic
For a simple setup (and cheap) i recommend the following hardware:
* Pzem004 [pzem004](https://pt.aliexpress.com/item/1005005011809371.html?spm=a2g0o.productlist.main.19.5418414eZh83tE&algo_pvid=8454c65c-03b6-4a26-8ade-455ebd2f6562&aem_p4p_detail=20230319070442432118256492480009205884&algo_exp_id=8454c65c-03b6-4a26-8ade-455ebd2f6562-9&pdp_ext_f=%7B"sku_id"%3A"12000031339112179"%7D&pdp_npi=3%40dis%21EUR%2119.58%2113.7%21%21%21%21%21%40211bea6216792346820083396d06fe%2112000031339112179%21sea%21PT%210&curPageLogUid=OIN8Ay9Odad3&ad_pvid=20230319070442432118256492480009205884_10&ad_pvid=20230319070442432118256492480009205884_10)
* Sonoff Basic

Install tasmotta firmware on Sonoff Basic

https://tasmota.github.io/docs/Getting-Started/

We also need to make some modifications to be able to send PZEM004 data to SonoffBasic's ESP.

https://tasmota.github.io/docs/PZEM-0XX/

[Pins to Solder](https://pt.aliexpress.com/item/1005003817088431.html?spm=a2g0o.productlist.main.23.11b52ac971BF2f&algo_pvid=a64e96e5-c127-4bad-8e7a-bd658d924bb0&aem_p4p_detail=2023031907185916624757568428480009278107&algo_exp_id=a64e96e5-c127-4bad-8e7a-bd658d924bb0-11&pdp_ext_f=%7B"sku_id"%3A"12000027261741401"%7D&pdp_npi=3%40dis%21EUR%212.77%212.17%21%21%21%21%21%40211be17616792355397874289d0714%2112000027261741401%21sea%21PT%210&curPageLogUid=I8QPvsA0j5c7&ad_pvid=2023031907185916624757568428480009278107_12&ad_pvid=2023031907185916624757568428480009278107_12)

[Cables](https://pt.aliexpress.com/item/32996173648.html?spm=a2g0o.productlist.main.13.204238dev7Oeh8&algo_pvid=e013f00b-5151-488f-99ac-f01f92196089&aem_p4p_detail=202303190713254193989652506850009043449&algo_exp_id=e013f00b-5151-488f-99ac-f01f92196089-6&pdp_ext_f=%7B"sku_id"%3A"12000031133062777"%7D&pdp_npi=3%40dis%21EUR%212.22%210.01%21%21%21%21%21%40211bf3f116792352053883153d0761%2112000031133062777%21sea%21PT%210&curPageLogUid=feIrYxTaXX8a&ad_pvid=202303190713254193989652506850009043449_7&ad_pvid=202303190713254193989652506850009043449_7)

## Software Requirements
* Mosquitto MQTT Broker
* NodeRed
* Nginx
* Java (For Backend, TBD)
* Prometheus or TimescaleDB or InfluxDB (TBD)