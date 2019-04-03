[Installation](#Install)

[Configuration](#Configure)

[Setup with IFTTT](#Setup-with-IFTTT)

[Setup with Home Assistant](#Setup-with-Home-Assistant)

[Troubleshooting](#Troubleshooting)


###  Install

1. Mount the WiFi Doorbell next to your wired doorbell transformer. If the doorbell transformer is not accessible, the WiFi Doorbell can also be wired directly to the chime.

2. See the wiring diagram below. The input (J1) does not have polarity and can be connected to the white or red wires from the doorbell wires.
   ![](https://github.com/fireflyelectronix/wifidoorbell/blob/master/images/wiring-diagram.png)
   ![](https://github.com/fireflyelectronix/wifidoorbell/blob/master/images/wiring-diagram-2.png)

Technical Note | Description
---------------|--------------
Lighted Doorbell Switch | This only applies if you have disconnected the chime in order to silence the chime. If you choose to disconnect chime, the doorbell switch must not have a bulb or other component installed. Remove the bulb and/or diode from the switch.

###  Configure

1. Remove the top cover of the enclosure by squeezing the top and bottom. The top cover snaps on with no fasteners. 
   ![](https://github.com/fireflyelectronix/wifidoorbell/blob/master/images/remove-cover.png)

2. Within 10 seconds after installing the battery, press and hold the pushbutton (SW1) until the blue led starts to blink.
   ![](https://github.com/fireflyelectronix/wifidoorbell/blob/master/images/button-press.png)

3. Connect to the WiFi Doorbell’s WiFi access point named Firefly-xxxxxx

4. The configuration portal will automatically pop-up. You can also scan the QR code on the bottom of the device which will bring you to http://192.168.244.1

5. Tap on Configure Device button
   ![](https://github.com/fireflyelectronix/wifidoorbell/blob/master/images/ConfigureDevice.png)

6. Tap on your local WiFi network name in the list and enter your WiFi password. Enter other settings and click save.
   ![](https://github.com/fireflyelectronix/wifidoorbell/blob/master/images/Settings.png)

###  Setup with IFTTT

1. Navigate to the IFTTT website https://ifttt.com/my_applets

2. Click on the New Applet button and click on +this

3. Search for the Webhooks service
   ![](https://github.com/fireflyelectronix/wifidoorbell/blob/master/images/choose-service.PNG)

4. Name the event doorbell
   ![](https://github.com/fireflyelectronix/wifidoorbell/blob/master/images/event-name.PNG)

5. Search and choose the action service Notifications. Choose Rich Notifications
   ![](https://github.com/fireflyelectronix/wifidoorbell/blob/master/images/action-service.PNG)

6. Fill in the action fields as shown below and click create action. The image URL field can display an image from your front camera. The example shown is using a FOSCAM camera. The WiFi Doorbell also passes the battery voltage to IFTTT in a JSON document. You can add 'value1' to your IFTTT notification message by clicking on Add Ingredient. 
   ![](https://github.com/fireflyelectronix/wifidoorbell/blob/master/images/action-fields.PNG)

7. Find your IFTTT Key for your account. This should be located here. https://ifttt.com/services/maker_webhooks/settings Copy your key and paste it into the IFTTT Key field on the WiFi Doorbell configuration page.
   ![](https://github.com/fireflyelectronix/wifidoorbell/blob/master/images/copy-ifttt-key.png)
   ![](https://github.com/fireflyelectronix/wifidoorbell/blob/master/images/ifttt-screenshot-crop.png)

###  Setup with Home Assistant

Home Assistant is a great open source home automation hub. If you do not have Home Assistant already setup, follow these links to get setup.

The best setup is to run on a Raspberry Pi. We like to run the Hass.io version which is great for beginners.

1. Install Home Assistant. https://www.home-assistant.io/hassio/

2. Install and setup the Mosquitto MQTT Broker on your Home Assistant Hub. https://www.home-assistant.io/addons/mosquitto/

If you want to learn more about Home Assistant, there are some great channels on YouTube dedicated to Home Assistant setup and configuration. We have learned a lot from these channels.

BRUH Automation - https://www.youtube.com/channel/UCLecVrux63S6aYiErxdiy4w

DrZzs - https://www.youtube.com/channel/UC7G4tLa4Kt6A9e3hJ-HO8ng

3. (Optional) Setup a camera to use with your notification. Depending on your camera, please see these instructions. https://www.home-assistant.io/components/camera/

Home Assistant supports many different camera makes. Find yours on their webpage to follow the instructions specifically for your camera.

4. Add the automation to Home Assistant. Click on Configuration on the left sidebar. Click on the + in lower right to add a new automation.
   ![](https://github.com/fireflyelectronix/wifidoorbell/blob/master/images/HA-config-automate.png)

5. Add a Trigger. Select MQTT for Trigger type. The topic that you enter must match the topic you added in the WiFi Doorbell configuration portal. The default topic is doorbellsensor/status
   ![](https://github.com/fireflyelectronix/wifidoorbell/blob/master/images/mqtt-trigger.png)

6. Add an Action. In this example we are calling the notify.ios Service. You can call other services to create some cool automations such as blinking your lights.
   ![](https://github.com/fireflyelectronix/wifidoorbell/blob/master/images/mqtt-action.png)

7. Optional: Add an MQTT Sensor to Home Assistant. 

The WiFi Doorbell sends the battery voltage each time the doorbell is pressed. This is sent in a JSON document as 'batt'. Add this to the configuration.yaml file. The battery voltage is sent as the main MQTT topic with "/battery" added at the end. 

```
sensor:
  - platform: mqtt
    state_topic: "doorbellsensor/status/battery"
    value_template: '{{value_json.batt}}'
    unit_of_measurement: "Volts"
    name: "WiFi Doorbell"
```

###   Troubleshooting

Issue | Solution
------|---------
WiFi Doorbell not sending MQTT or IFTTT | Measure the AC voltage at J1. If you are measuring voltage, the WiFi Doorbell may be stuck in reset. When there is AC voltage at J1, the WiFi Doorbell reset is being held low.
Can't enter config portal when pressing SW1 | If you do not press SW1 within 10 seconds of installing the batter, the WiFi Doorbell has entered sleep mode. Remove the battery, re-install battery, press and hold SW1 within 10 seconds until the blue LED starts to blink.
