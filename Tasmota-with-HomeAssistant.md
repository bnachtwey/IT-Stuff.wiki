Monitoring a _Itron ACE3000 Typ 260_ with a _Hichi IR_ Head using MQTT and HomeAssistant

Well, there are already many guides in the web like

* by [Simon42](https://community.simon42.com/t/itron-ace3000-typ-260-mit-tasmota-auslesen/13610)
* 
* 
but all these do not contain a step-by-step schedule I need, when dealing with it once a year or less often :-(

So, how to do?

1. Buy a IR Head
2. Flash / update the ESP8266 
   * you do need a binary with scripting enabled!
   * the "regular images provided by (Theo Arends)[https://github.com/arendst/Tasmota/releases] do not include scripting.
   * espically the _1M_ controllers have to less space to update the image, you need to do the upgrade in two steps
     * update to the _minimal version_ of the next release, <br>
       replace `http://ota.tasmota.com/tasmota/release/tasmota.bin.gz` <br> with `http://ota.tasmota.com/tasmota/release/tasmota-minimal.bin.gz` in the upgrade GUI <br> **BUT** in many cases the upgrade fails back to the minimal release if the space is not sufficient.
     * update to the next full image
   * replace in the second update step the _regular image_ with one including scripting, e.g. provides by (Ottelo)[https://ottelo.jimdofree.com/stromz%C3%A4hler-auslesen-tasmota/#Downloads]