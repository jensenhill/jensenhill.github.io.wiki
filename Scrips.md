# `qr-export.js`

This JavaScript file contains the program code for the post-scan menu. One button exports the QR code's decoded data via email. It opens the email client and reads the data from the QR Data container, line-by-line, before appending it to an email with the date of scan. The other button will allow the user to scan a new code; it executes the `restart()` function in qr-scanner.js.


# `qr-history.js`

This JavsScript file contains the program code responsible for the QR History function (display of all previously scanned QR codes). It needs to both store a code once one is successfully scanned (`storeCode()`) and print all stored codes (`displayCodes()`) on start-up.

QR code data is stored in a flat file on the browser (Local Storage), so users keep their data between uses.

# `qr-scanner.js`
This JavaScript file contains the core function `startCamera()`, which is responsible for starting the camera stream, reading a QR code and calling the `outputData()` function.

It acts as the main script file, importing `outputData()`, `findType()` and `outputType()` from the external JavaScript file `qr-output.js`.

It also contains the `restart()` procedure which will restart the script after resetting the relevant variables and elements to their original state.

# `qr-output.js`
This JavaScript file contains three functions that are responsible for handling the QR code data and displaying it on the application.

* `outputData()` - the core function, takes the data decoded from the QR code (`codeData`) and formats the output depending on the type of data. It must call the function `findType()` before it can select the appropriate switch/case statement (data type). 
  * Each case statement will:
    * Call the function `outputType()` to inform the user which data type has been decoded.
    * Output the actual data appropriately.
* `findType()` - takes the data decoded from the QR code (`codeData`) and runs 12 substring tests on the first series of characters. These characters will contain the information that tells us the type of data decoded, so we can simply compare it to a series of pre-defined strings. (e.g. decoded SMS messages must start with the six characters `SMSTO:`). A corresponding integer is returned to the `outputData()` function.

>  Data Type | Integer Returned | URI
> -- | -- | --
> 0 | URL | WWW / HTTP / HTTPS
>  1 | Email | MATMSG / MAILTO
>  2 | Telephone Number | TEL
>  3 | EPC | BCD
>  4 | SMS | SMS / SMSTO / MMS / MMSTO
>  5 | Maps | GEO
>  6 | Calendar | BEGIN:VEVENT
>  7 | Wi-Fi | WIFI
>  8 | Market | MARKET
>  9 | Swiss Payment | SPC
>  10 | vCard | BEGIN:VCARD
>  11 | MeCard | MECARD
>  12 | Bitcoin | BITCOIN
>  13 | Ethereum | ETHEREUM
>  14 | Litecoin | LITECOIN
>  15 | Bitcoin Cash | BITCOINCASH
>  16 | Dash | DASH
>  17 | Text | N/A

* `outputType()` - takes the string version of the data and writes it to the HTML element with iD `data-type`.
* `outputURL()` - outputs the URL to the user, as a clickable hyperlink. If the URL is scanned and categorised as malicious, then the user is prompted to confirm they wish to proceed. Otherwise, the new tab will open automatically once clicked.
* `outputRaw()` - outputs the decoded data (before formatting) to a `details` container.

# `url-scan.js`

This JavaScript file contains the program code for scanning a URL for malware and Cyrillic characters. It contains functions that output the scan results with a risk rating and detailed breakdown/table.

The risk rating is calculated using the number of engines reporting the URL to be "suspicious" and "malicious". Each engine is given an equal weighting of 0.2 (20%) for malicious and 0.1 (10%) for suspicious. The score uses the logarithm of this count (plus one) to adjust the risk score, so that the increase in risk is not proportionate to the increase in triggered engines. A positive Cyrillic test will increase the score by 0.4 (+40%).

This file should also contain the API key for the VirusTotal API (line 2). You can read more about this requirement on the [Installation page](https://github.com/jensenhill/jensenhill.github.io/wiki/Getting-Started#modifying-the-program-code).
