# Device Profiles

Since the Android framework is not built to accommodate customly rendered app widgets, certain workarounds must be used. The purpose of this feature is to enable correct rendering on all Android devices, by configuring the exact dimensions used when drawing the widget.

Please note: This feature is only needed if you wish to change the rendering settings for AF Weather Widget. Depending on your device you may never need this feature, as the standard settings work on most devices.

The feature enables the following:

* Synchronize with the AF database to get the most popular, and thus likely correct, dimensions for your device.
* Calibrate the widget to any device through the use of a calibration pattern.
* Upload the calibrated dimensions to the AF database where they will be available to other users.
* Locking the widget to render strictly in either landscape or portrait mode.

## Synchronize

After activating “device specific dimensions” in the Device Profile activity, you can choose to synchronize against the AF online database. If valid dimensions already exist for your device, you will be able to use these directly. A message below each dimension will inform you if; a) No data was found for the dimension, b) User-submitted data was found for the dimension, or c) Recommended data was found for the dimension.

Dimension data which is recommended will almost certainly be correct for your device, as it has been manually approved. If no useful data was found through synchronizing with the database, you can manually calibrate the widget.

## Calibration

1. Start by entering the AF configuration screen by tapping the widget, then select [Device Profiles].
2. Select [Activate device specific dimensions].
3. Press the calibration button. If you are calibrating an existing widget, this will return you to the homescreen. If you are making a new widget, please select [Apply Settings].
4. Increase or decrease the current dimension value by tapping the [+] and [-] icons on the widget. Find the value for which the rendered image is only straight lines, and not blurred by interference artifacts.
5. When the correct dimension value has been found, tap the center of the widget to proceed to the vertical calibration. Repeat step #5 for the vertical dimension, then tap the center again.
6. The settings will now be applied to the widget. If the widget fails to render, you should get a message saying this, and offering you an option to revert to standard settings by tapping the widget. If this happens, make sure that you have found the right dimension values by repeating the process.

You can reset the configurated values by using the back arrow on the right in the device profile activity.

## Submitting

After successfully calibrating the widget on your device, you can submit the dimension values you have found to the AF database. This is done by using the [Submit] button for the calibrated dimension (portrait or landscape), in the device profile activity.

The submission is anonymous, and only dimension values are uploaded.