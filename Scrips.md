# `qr-scanner.js`
This JavaScript file contains the core function `startCamera()`, which is responsible for starting the camera stream, reading a QR code and calling the `outputData()` function.

It acts as the main script file, importing `outputData()`, `findType()` and `outputType()` from the external JavaScript file `qr-output.js`.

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


# Diagram
