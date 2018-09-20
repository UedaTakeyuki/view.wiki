# PIR Sensor

![PIR Sensor](https://3.bp.blogspot.com/-tis-tsegKcA/W6Dj8Mf0LNI/AAAAAAAAA4k/ofs1Ygf04ZMK-Z04sbvsZhBSIUBwhewygCLcBGAs/s400/2018-09-18%2B15.28.09.jpg)

There are many type of Human Detection Sensor, some of these watching infrared light ray and cache shutting out of this, or some these using Millimeter-wave radar.  
***PIR(Passive Infrared Ray) Sensor*** is on of these Human Detection Sensor which watch the change of thermal infrared emitted from hot object like ***Humans***, ***Birds***, and ***Mammals***.  

The sensor consist of ***lens*** for thermal infrared (white plastic tip in the picture below) and ***detector device***.  

![lens & device](https://2.bp.blogspot.com/-ZBRQpcLb5vs/W6GpaLZTiGI/AAAAAAAAA5E/SFQwWkPUqC8zNWj79YK4ptIMMv2iHhm_ACLcBGAs/s320/2018-09-18%2B15.28.27.jpg)

Both parts are inexpensive parts and detector is low current consumption parts.
So, the ***advantage to use PIR sensor*** for Human Detection is:

- Inexpensive
- Low current consumption

# Connect PIR Sensor to Raspberry Pi
![GPIO PIN](https://4.bp.blogspot.com/-HPvFO8Ykf00/W6Gu0I8TELI/AAAAAAAAA50/zqGwUVN6Qs4aRC1MpkKabiY3ttLq_ycagCLcBGAs/s320/2018-09-18%2B15.29.12%2B%25E3%2581%25AE%25E3%2582%25B3%25E3%2583%2592%25E3%2582%259A%25E3%2583%25BC.jpg)

HC-SR501 has 3 of GPIO PIN for Vin, Signal, and GND. Connect each pin by [Female to Female Jumper Cables](https://www.ebay.com/itm/40PCS-Dupont-Wire-Ribbon-Jumper-Cables-10cm-Female-To-Female-1P-1P-For-Arduino/263111413104?hash=item3d42a98d70:g:2XMAAOSwxXBZetO8) as:

- Vin and RPi 5V
- Signal and RPi GPIO18(BCM)
- GND and GND

Please refer following pictures:
![connection with RPi](https://camo.qiitausercontent.com/dba6fbac5aca84e94341dacc3d2982f9635ca7f9/68747470733a2f2f71696974612d696d6167652d73746f72652e73332e616d617a6f6e6177732e636f6d2f302f34363534342f37366638613238642d313764302d376533612d376136342d3531333862633364373566632e706e67)

```
 +-----+-----+---------+------+---+---Pi B+--+---+------+---------+-----+-----+
 | BCM | wPi |   Name  | Mode | V | Physical | V | Mode | Name    | wPi | BCM |
 +-----+-----+---------+------+---+----++----+---+------+---------+-----+-----+
 |     |     |    3.3v |      |   |  1 || 2  |   |      | 5v      |     |     |
 |   2 |   8 |   SDA.1 |   IN | 1 |  3 || 4  |   |      | 5v      |     |     | --> to Vin
 |   3 |   9 |   SCL.1 |   IN | 1 |  5 || 6  |   |      | 0v      |     |     | --> to GND
 |   4 |   7 | GPIO. 7 |   IN | 1 |  7 || 8  | 1 | ALT0 | TxD     | 15  | 14  |
 |     |     |      0v |      |   |  9 || 10 | 1 | ALT0 | RxD     | 16  | 15  |
 |  17 |   0 | GPIO. 0 |   IN | 0 | 11 || 12 | 0 | IN   | GPIO. 1 | 1   | 18  | --> to Signal
 |  27 |   2 | GPIO. 2 |   IN | 0 | 13 || 14 |   |      | 0v      |     |     |
 |  22 |   3 | GPIO. 3 |   IN | 0 | 15 || 16 | 0 | IN   | GPIO. 4 | 4   | 23  |
 |     |     |    3.3v |      |   | 17 || 18 | 0 | IN   | GPIO. 5 | 5   | 24  |
 |  10 |  12 |    MOSI |   IN | 0 | 19 || 20 |   |      | 0v      |     |     |
 |   9 |  13 |    MISO |   IN | 0 | 21 || 22 | 0 | IN   | GPIO. 6 | 6   | 25  |
 |  11 |  14 |    SCLK |   IN | 0 | 23 || 24 | 1 | IN   | CE0     | 10  | 8   |
 |     |     |      0v |      |   | 25 || 26 | 1 | IN   | CE1     | 11  | 7   |
 |   0 |  30 |   SDA.0 |   IN | 1 | 27 || 28 | 1 | IN   | SCL.0   | 31  | 1   |
 |   5 |  21 | GPIO.21 |   IN | 1 | 29 || 30 |   |      | 0v      |     |     |
 |   6 |  22 | GPIO.22 |   IN | 1 | 31 || 32 | 0 | IN   | GPIO.26 | 26  | 12  |
 |  13 |  23 | GPIO.23 |   IN | 0 | 33 || 34 |   |      | 0v      |     |     |
 |  19 |  24 | GPIO.24 |   IN | 0 | 35 || 36 | 0 | IN   | GPIO.27 | 27  | 16  |
 |  26 |  25 | GPIO.25 |   IN | 0 | 37 || 38 | 0 | IN   | GPIO.28 | 28  | 20  |
 |     |     |      0v |      |   | 39 || 40 | 0 | IN   | GPIO.29 | 29  | 21  |
 +-----+-----+---------+------+---+----++----+---+------+---------+-----+-----+
 | BCM | wPi |   Name  | Mode | V | Physical | V | Mode | Name    | wPi | BCM |
 +-----+-----+---------+------+---+---Pi B+--+---+------+---------+-----+-----+
```

![connection with RPi](https://1.bp.blogspot.com/-Qc8yKYxwndQ/W6Gyw14D4oI/AAAAAAAAA6U/KS46rrP2lbUGf-oooKyKVCEnSMUDUNagACLcBGAs/s320/2018-09-18%2B15.34.59.jpg)


In case, you can adjust sensitivity and duration by ***rotary switch*** as follows:

![rotary switch](https://2.bp.blogspot.com/-qMt49l01HnQ/W6Gu0jyFFkI/AAAAAAAAA6A/f3mHgf1evBgkTR4Oiv4J2kPN_gRYVJYSACEwYBhgL/s320/2018-09-18%2B15.29.43%2B%25E3%2581%25AE%25E3%2582%25B3%25E3%2583%2592%25E3%2582%259A%25E3%2583%25BC.jpg)

# References
- Low cost PIR sensor [HC-SR501](https://www.ebay.com/sch/i.html?_odkw=web+camera&_udlo=10&_udhi=300&_osacat=0&_from=R40&_trksid=m570.l1313&_nkw=hc-sr501&_sacat=0) on eBay
- [Low cost WebCam](https://www.ebay.com/sch/i.html?_from=R40&_nkw=web%20camera&_sacat=0&LH_TitleDesc=0&_udlo=10&_udhi=300&rt=nc) on eBay
- [Female to Female Jumper Cable](https://www.ebay.com/itm/40PCS-Dupont-Wire-Ribbon-Jumper-Cables-10cm-Female-To-Female-1P-1P-For-Arduino/263111413104?hash=item3d42a98d70:g:2XMAAOSwxXBZetO8) on eBay

- [my Original Blog by Japanese](https://qiita.com/UedaTakeyuki/items/dd4365cefdb7293f79f6) written at 22th, Apr, 2015.