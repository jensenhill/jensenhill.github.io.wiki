# `qr-scanner.js`
This JavaScript file contains the core function `startCamera()`, which is responsible for starting the camera stream, reading a QR code and calling the `outputData()` function.

It acts as the main script file, importing `outputData()`, `findType()` and `outputType()` from the external JavaScript file `qr-output.js`.

# `qr-output.js`
This JavaScript file contains three functions that are responsible for handling the QR code data and displaying it on the application.

* `outputData()` - the core function, takes the data decoded from the QR code (`codeData`) and formats the output depending on the type of data. It must call the function `findType()` before it can select the appropriate switch/case statement (data type). 
  * Each case statement will:
    * Call the function `outputType()` to inform the user which data type has been decoded.
    * Output the actual data appropriately.
* `findType()` - takes the data decoded from the QR code (`codeData`) and runs 12 substring tests on the first series of characters. These characters will contain the information that tells us the type of data decoded, so we can simply compare it to a series of pre-defined strings. (e.g. decoded SMS messages must start with the six characters "SMSTO:"). A corresponding integer is returned to the `outputData()` function.

>  Data Type | Integer Returned 
> -- | --
> 0 | URL
>  1 | Email
>  2 | Telephone Number
>  3 | EPC
>  4 | SMS
>  5 | Maps
>  6 | Calendar
>  7 | Wi-Fi
>  8 | Bookmark
>  9 | Bit Coin
>  10 | vCard
>  11 | MeCard
>  12 | Text

* `outputType()` - takes the string version of the data and writes it to the HTML element with iD `data-type`.
* `specialCharacters()` - URIs may have encoded special characters. This function replaces any special characters with their ASCII character.


# Diagram
