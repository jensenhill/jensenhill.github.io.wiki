**Installation Overview**

The application must be run on a server; it uses JavaScript modules, which require the HTTP(S) protocol. Below, you can find instructions for `Installing VS Code`, `Modifying the program code` and `Running the live server on VS Code`. You do not have to use VS Code to implement a live server, but it is recommended.

If you do not need the instructions on setting up VS Code or Live Server, then please pay particular attention to `Modifying the program code`. The application will not work without adding the API key.

## Installing VS Code
1. Download and install the latest version for your operating system (https://code.visualstudio.com/Download).
2. Navigate to Explorer, on the left tab, and select Clone Repository.
3. Once prompted, enter the repository URL: https://github.com/jensenhill/jensenhill.github.io
4. Once prompted, open the repository and select "_Yes, I trust the authors."_

  You should now see the project files appear on the left.

  ![image](https://github.com/jensenhill/jensenhill.github.io/assets/91635059/a64c55f3-dfaa-421b-a7a0-b6b0233b3a15)

## Modifying the program code
The application requires an API key, which has been omitted from the repository for security reasons.
1. Copy the API key from this document on the UoP Sharepoint:
   - https://liveplymouthac-my.sharepoint.com/:w:/g/personal/jensen_hill_students_plymouth_ac_uk/ESDDYyRtrGJKsnG2ZZEVo9wBzKKVVnrH8bjzRIWhwYJ-pQ?e=GRse1Z
   - Note: You must be a member of the Microsoft UoP organisation to access this file.
2. On VS Code, insert the API key into url-scan.js (javascript > url-scan.js) where indicated on line 2.

  A screenshot on the Sharepoint document shows how it should look.

## Running the live server (VS Code)
1. Navigate to Extensions, on the left tab, and install the "Live Server" extension.
2. After installation, you should notice the button "Go Live" has appeared (bottom right).

  ![image](https://github.com/jensenhill/jensenhill.github.io/assets/91635059/0c9630a8-5cb4-4b1b-973b-4a33f41d9634)

  **You are now ready to click "Go Live" to execute the application.**


# How to Scan a QR Code 

1. Open the application with your web browser (see Installation for more information).
2. When prompted by the browser, click "Allow" to grant camera access. This is required for the application to see the QR code.
   - If **successful**, you will see your camera stream appear and the message "```Searching for a QR code```"
   - If **unsuccessful**, you will see an alert at the top of the page. For more information, see [Granting Camera Permission](https://github.com/jensenhill/jensenhill.github.io/wiki/Troubleshooting#granting-camera-permission).
3.  Line up the QR code into the camera view. The application will automatically scan it once detected.
    - If a QR code is **not** automatically scanned, then it means the code is illegible. For more information see [Unable to Read a QR Code](https://github.com/jensenhill/jensenhill.github.io/wiki/Troubleshooting#unable-to-read-a-qr-code).

> **Note:** QR Inspector will continue to try and automatically scan a QR code until one is detected. You do **not** need to refresh the page.