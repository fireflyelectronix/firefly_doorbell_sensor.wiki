[Installation](#Install)

[Configuration](#Configure)

[Setup with IFTTT](#Setup-with-IFTTT)

[Setup with Home Assistant](#Setup-with-Home-Assistant)


###  Install

1. Mount the WiFi Doorbell next to your wired doorbell transformer. If the doorbell transformer is not accessible, the WiFi Doorbell can also be wired directly to the chime.

2. See the wiring diagram below. The input (J1) does not have polarity and can be connected to the white or red wires from the doorbell wires.
   ![](https://github.com/fireflyelectronix/wifidoorbell/blob/master/images/wiring-diagram.png)
   ![](https://github.com/fireflyelectronix/wifidoorbell/blob/master/images/wiring-diagram-2.png)

###  Configure

1. Within 10 seconds after installing the battery, press and hold the pushbutton (SW1) until the blue led starts to blink.
   ![](https://github.com/fireflyelectronix/wifidoorbell/blob/master/images/button-press.png)

2. Connect to the WiFi Doorbell’s WiFi access point named Firefly-xxxxxx

3. The configuration portal will automatically pop-up. You can also scan the QR code on the bottom of the device which will bring you to http://192.168.244.1

4. Tap on Configure Device button
   ![](https://github.com/fireflyelectronix/wifidoorbell/blob/master/images/ConfigureDevice.png)

5. Tap on your local WiFi network name in the list and enter your WiFi password. Enter other settings and click save.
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

6. Fill in the action fields as shown below and click create action. The image URL field can display an image from your front camera. The example shown is using a FOSCAM camera.
   ![](https://github.com/fireflyelectronix/wifidoorbell/blob/master/images/action-fields.PNG)

7. Find your IFTTT Key for your account. This should be located here. https://ifttt.com/services/maker_webhooks/settings Copy your key and paste it into the IFTTT Key field on the WiFi Doorbell configuration page.
   ![](https://github.com/fireflyelectronix/wifidoorbell/blob/master/images/copy-ifttt-key.png)

###  Setup with Home Assistant
