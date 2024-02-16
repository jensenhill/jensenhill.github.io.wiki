# Examples (all supported types)

| Type of Data | Decoded Data | QR Code |
| ------------ | ------------------- | ------- |
| URL | https://www.plymouth.ac.uk/  | ![image](https://github.com/jensenhill/jensenhill.github.io/assets/91635059/ba000675-823a-46ad-a843-922550d1a82e) |
| Email | MATMSG:TO:john@johndoe.com;SUB:COMP1004;BODY:We need to build a SPA.;;  | ![image](https://github.com/jensenhill/jensenhill.github.io/assets/91635059/bf3f12c2-6438-48c9-929b-c83bce014955) |
| Telephone | tel:555-555-5555 | ![image](https://github.com/jensenhill/jensenhill.github.io/assets/91635059/02e9d091-4869-437d-a8bb-ae368532d153) |
| EPC (European Payment Code) | BCD 002 1 SCT RLNWATWW Doctors Without Borders AT973200000000518548 Emergency Donation Emergency aid donation - MSF | ![image](https://github.com/jensenhill/jensenhill.github.io/assets/91635059/f5406ec7-b09f-4695-993d-1bf312534f34) |
| SMS | smsto:555-555-5555:John Doe was here.  | ![image](https://github.com/jensenhill/jensenhill.github.io/assets/91635059/ad93623e-d1e6-47be-a85e-81eb3ccd568d) |
| Maps | geo:50.3776,4.1382 | ![image](https://github.com/jensenhill/jensenhill.github.io/assets/91635059/2f1be7fe-80e6-4c11-8c3c-a9cb7d26f0a0) |
| Calendar | BEGIN:VEVENT SUMMARY:COMP1004 Presentation DESCRIPTION:Arrive on time LOCATION:Smeaton Building DTSTART:20240414T171048Z END:VEVENT  | ![image](https://github.com/jensenhill/jensenhill.github.io/assets/91635059/c7f0b819-61fd-4a97-9dae-9a3776cfeb32) |
| Wi-Fi | WIFI:T:WEP;S:John Doe's Hotel;P:qwerty;H:true; | ![image](https://github.com/jensenhill/jensenhill.github.io/assets/91635059/041beac6-6212-4995-9fdf-f640c29a48e4) |
| Marketplace | market:com.ombiel.campusm.plymouthb | ![image](https://github.com/jensenhill/jensenhill.github.io/assets/91635059/02c629ab-519b-4ee8-b906-0f8aaac0ee67) |
| Swiss Payment | SPC 0200 1 CH450023023099999999A S Schreinerei Habegger & Söhne Uetlibergstrasse 138 8045 Zürich CH 287.30 EUR S Simon Glarner Bächliwis 55 8184 Bachenbülach CH SCOR RF192320QF02T3234UI234 Rechnungsnr. 10978 / Auftragsrnr. 3987 EPD | ![image](https://github.com/jensenhill/jensenhill.github.io/assets/91635059/3b73a62e-8897-4787-9725-b5db38414074) |
| vCard | Content Cell  | -- |
| MeCard | Content Cell  | -- |
| Bitcoin | Content Cell  | -- |
| Ethereum | Content Cell  | -- |
| Litecoin | Content Cell  | -- |
| Bitcoin Cash | Content Cell  | -- |
| Dash | Content Cell  | -- |
| Text | Content Cell  | -- |

https://qr-code-scanner.net/#paste

# Testing Malicious URLs
You can generate a URL QR code with https://www.qr-code-generator.com/.

You can find a list of malicious sites here: https://github.com/mitchellkrogza/The-Big-List-of-Hacked-Malware-Web-Sites/blob/master/.dev-tools/_strip_domains/domains.txt.

> Of course, be careful when testing this data and consider using a secure environment (VM).