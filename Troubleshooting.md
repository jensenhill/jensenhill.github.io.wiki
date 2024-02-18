# Granting Camera Permission

> **Note:** Be careful when changing your device's camera and privacy settings. Disabling certain protections may leave your device vulnerable to malicious sites. When following the instructions below, ensure that you understand the settings you are changing.

If you are receiving the "```Access to the camera has been denied```" or "```Awaiting camera permission```" error message, then you will need to reconfigure your settings to grant permission. The process of granting camera permission for a webpage can vary on different browsers and platforms. However, as a general rule of thumb, you can try the following steps:

* **Refresh the page**: some browsers will ask you for your camera permission each time the page is loaded.
* **Change your device's privacy settings**: some devices have privacy settings which can restrict applications' access to the camera. Check to see if your web browser has permission to use the camera in your device's settings.
* **Check your browser's privacy settings**: your browser may have settings that block new requests for the camera. Try using the search feature in your browser's settings to locate any camera-related settings.
   * Some browsers also keep blacklists (a list of websites with blocked permissions) - ensure that QR Inspector is not on this list.
* **Update the browser**: QR Inspector is designed to work on the latest browser version for improved stability and security. Check to see if your browser is up to date, as outdated versions may experience issues accessing the camera.
* If the steps above fail, then you can try searching for instructions specific to your browser and/or device online. 

![image](https://github.com/jensenhill/jensenhill.github.io/assets/91635059/c745c9b8-e9b3-413e-87a2-13ec9e0ce380)

# Unable to Read a QR Code

If you are still receiving the "```Searching for a QR Code```" message, this suggests that the QR code is illegible. This could be for one of two reasons:

1. **The QR code is not valid**. Part of the code may be missing, corrupt or incorrectly generated. In this case, QR Inspector (et al.) will be unable to read the code.
2. **The QR code is not clearly visible**. There are certain conditions which can make it harder for scanners to read the codes, so ensure that:
   - the code is well-lit.
   - the code is not overexposed. This can be particularly problematic with codes printed on glossy paper.
   - the entire code is placed within the camera view.
   - the code is not too far away. Aim to fill the majority of the camera view.
   - the resolution is too low. This can be particularly problematic with codes displayed on screens.

> QR Inspector will continue to try and scan a QR code until one is detected. You do **not** need to refresh the page.