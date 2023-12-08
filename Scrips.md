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

>  Data Type | Integer Returned | URI | Example
> -- | -- | -- | --
> 0 | URL | WWW / HTTP / HTTPS | HTPPS://GITHUB.COM
>  1 | Email | MATMSG / MAILTO | MATMSG:TO:john@doe.com;SUB:Important Email;BODY:Important text.;;
>  2 | Telephone Number | TEL | TEL:0000
>  3 | EPC | BCD | BCD\n001\n1\nSCT\nBPOTBEB1\nRed Cross of Belgium\nBE72000000001616\nEUR1
>  4 | SMS | SMS / SMSTO / MMS / MMSTO | sms:9052091223:Important message
>  5 | Maps | GEO | GEO:10.00000,-10.00000,0
>  6 | Calendar | BEGIN:VEVENT | BEGIN:VEVENT\nSUMMARY:Important event\nLOCATION:London\nDTSTART:20231207T120000\nDTEND:20231207T120000 DESCRIPTION:Important description\nEND:VEVENT
>  7 | Wi-Fi | WIFI | WIFI:T:WPA;S:TP-Link_015040;P:sISl94&(8Akl;H:true;;
>  8 | Market | MARKET | MARKET://search?q=pub%3AFacebook
>  9 | Cryptocurrency | BITCOIN / DASH / ETHEREUM / LITECOIN
>  10 | vCard | BEGIN:VCARD
>  11 | MeCard | MECARD
>  12 | 
>  13 |
>  14 |
>  15 |
>  16 |
>  17 |
>  12 | Text | N/A

* `outputType()` - takes the string version of the data and writes it to the HTML element with iD `data-type`.


# Diagram
