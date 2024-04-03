# QR Code Scanning
* The user will be asked for permission for the website to access the camera.
  * If they ‘Block Access’, then the website should not proceed further, and an error or alert should clearly outline this to the user.
  * If they ‘Allow Access’, then the website should proceed further.
* The application will prioritise accessing the rear-facing camera, which is most used to scan QR codes. If there is no rear-facing camera, then the application will try looking for a front-facing camera. If all else fails, inform the user that there is an error.
![Picture1](https://github.com/jensenhill/jensenhill.github.io/assets/91635059/cb774891-51ac-4298-8973-9d367693149c)
* The user will see their camera stream appear, so that they can centre the QR code to be read.
* There will be a message stating that a QR code has not yet been detected/is actively scanning for a code.
* Once the QR code has been scanned, the camera stream will be terminated and removed from the screen. The QR contents should be clearly displayed in a data type and its respective fields.
* The data output should be clearly displayed where the error messages/prompts previously were.
* Once a code is successfully scanned, a button that allows the user to scan a new code should appear.
  * It should be located around the centre of the screen, preferably where the camera stream was originally.
* After each successful scan, a new entry should be added to the QR History panel.

# Data Handling
* Once a code has been scanned, the type of data encoded in the QR code should be displayed as text on the screen.
* The data will undergo validation (type check), where it is checked against each identifier (excluding for URLs and text, which are checked manually).
  * URIs/identifiers will include the colons where possible. This will reduce the likelihood of an incorrect identifier being selected if they are similar, especially if new formats are supported in the future.
* A user-friendly title will accompany each line of extracted data. For example, “**Address:** 10 Downing Street, London, SW1A 2AA.”
* These lines for the output will be packaged in the “data-contents” container.

![image](https://github.com/jensenhill/jensenhill.github.io/assets/91635059/18828124-f51b-44ea-bed5-ce7e69e11d90)
![image](https://github.com/jensenhill/jensenhill.github.io/assets/91635059/609a96fb-0d84-435b-a84a-25d4f11378f7)
![image](https://github.com/jensenhill/jensenhill.github.io/assets/91635059/fbab5258-137c-4670-97e2-3517bd097f44)
![image](https://github.com/jensenhill/jensenhill.github.io/assets/91635059/6007488f-3a19-4425-8da8-e48e3004a3d1)

# URL Scanning
* The URL should undergo two types of checks:
  * VirusTotal Check: Checking for malware on the URL’s target page, using VirusTotal’s API.
  * Homograph Check: Checking for any non-ASCII characters contained in the URL, looking for any homograph attacks.
* The scan should return a calculated risk score. These simplify the threat level for users will little understanding of the analytical results.
  * The risk score should consider the results from both checks, where each one has a specified weighting:
    * VirusTotal returns number of “malicious” events. Weighting of 0.2 is applied.
    * VirusTotal returns number of “suspicious” events. Weighting of 0.1 is applied.
    * Homograph presence. Weighting of 0.4 is applied.
  * For VirusTotal engines that report “malicious” or “suspicious” - use logarithms to adjust the risk increase.
    * As the number of triggered engines increases, the magnitude of which the risk rating increases will decrease.
    * Each engine is given an equal weighting relative to each other; no engine is more important than another.
  * The risk score is represented as a percentage, and so the maximum risk score is capped at 100%.

![Picture2](https://github.com/jensenhill/jensenhill.github.io/assets/91635059/1ce202c3-3b6c-4daf-9197-b7e613ee2b0b)

* An option to expand the information should be included for the benefit of security-sceptics.
   * This will show the malware scan breakdown (engine triggered & threat type) and homograph status.
* If a URL scan fails or has not been fully completed, attempt it only three more times with a suitable time interval (3 seconds).

# QR Data Export
* Once the code is successfully scanned, the export button should appear.
  * The button should be prioritised and placed around the centre of the screen.
* When a user hovers over the button, the text “Export via Email” will appear.
* The button should have the title “Export via Email” and have a complementary icon associated with exporting data.
* The button should only become visible once a code is successfully scanned.   * There is no need for it to be present beforehand; its presence may cause confusion.
* The email should be formatted as follows:


***
> From: `<user’s email>`

> To: `<empty>`

> Subject: [QR Inspector] Scanned QR Code

> Body:

> Datatype: `<type>`

> `Line 1 …`

> `Line 2 …`

> `…`

> This QR code was scanned on `<day> <month> <year> <time> <time zone>`

***

# QR History
* There should be a flat file stored on the user’s computer (browser).
  * There should be a JSON input from the flat file.
    * i.e. reading the history of QR codes as a JSON string
  * There should be a JSON output to the flat file.
    * i.e. adding the scanned code to the history of QR codes as a JSON string.
* When the page is first opened, the application should attempt to display the previously scanned codes in the relevant container on the side of the screen.
  * If the user does not have any codes stored locally, then a message should read “No data to display.”
* Each entry should contain the QR code’s data, how long ago it was scanned and a button that copies the code to the clipboard.
  * The time since scan should be something along the lines of “an hour ago”, “yesterday” or “two years ago”.
  * The copy button should be a small clipboard icon so that it takes up minimal space.
    * Once clicked, there should be positive feedback to show that the contents have been copied to the clipboard, e.g. a tick or changes colour.
* If there are too many entries to fit on the panel, the user should be no (vertical) overlap. The user should be able to scroll down with a scrollbar.

# Accessibility
* Accessibility must meet WCAG 2.1 Level AA, but ideally meet most WCAG 2.1 Level AAA criteria.
  * Provision of text alternatives that convey the idea of scanning the QR code and explain which camera the application will attempt to access.
  * Intuitive page structure: QR code in the centre, QR code history on the left, QR data on the right and an error message at bottom.
  * Provision of alternative messaging other than colour, i.e. instead of setting a red background colour to indicate an error, provide an error message containing text.
  * Avoidance of audio-compliance criteria; do not include sound effects.
  * Keyboard navigation should be possible. Users should be able to click all buttons only using a keyboard.
  * There are no time limits; the scanner should continue to detect QR codes for as long as the webpage is open (and a code has not been detected already).
  * Ensure that there are no flashing lights or rapidly moving elements. For the avoidance of doubt, do not use any transitions.
  * Do not include images with text. 
  * Create and test all elements for responsive design. Users should be able to resize up to 200% without the use of assistive technology. In other words, when a user zooms in using the browser, ensure that the text is still readable and there are no overflow issues.
  * The camera access decision is remembered when the page is refreshed or if the user decides to scan another code.
  * Meet the relevant Level AAA colour contrast requirements (7:1 normal text and 4.5:1 large text, etc.)
The only WCAG 2.1 Level AAA criteria that can be ignored are those requiring built-in options to change the size of text, change the brightness, contrast, etc.
  * This would take too long to develop; it is likely out of scope for this project.


