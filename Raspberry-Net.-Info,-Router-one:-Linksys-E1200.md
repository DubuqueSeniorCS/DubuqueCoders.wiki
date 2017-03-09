# Router one: Linksys E1200
(The one on Mrs. Goranson's desk)

Wi-Fi name = Linksys for coders

raspberrypil 192.168.1.131::5901

Router 10.31.203.182

SSH by default


//| First Header  |     SSH       |  VNC  |
//| ------------- | ------------- | ----- |
//| pi1  | 22  | 5901  |
//| pi2  | 26  | 5902  |
//| pi3  | 24 | 5903  |
//| pi4  | 25 | 5904  |
//| pi5  | 27 | 5905  |

| Application name  | External Port |  Internal Port | Device IP# |
| ------------- | ------------- | ----- | ------- |
| rp1 ssh | 22 |  |  |
| rp1 vnc | 5901 |  |  |
| ------- | ------- | ------- | ------- |
| rp2 shh | 26 |  |  |
| rp2 vnc | 5902 |  | |
| ------- | ------- | ------- | ------- |
| rp3 ssh | 24 |  |  |
| rp3 vnc | 5903 |  | |
| ------- | ------- | ------- | ------- |
| rp4 ssh | 25 |  | ... |
| rp4 vnc | 5904 |  | ... |
| ------- | ------- | ------- | ------- |
| rp5 ssh | 27 |  | ... |
| rp5 vnc | 5905 |  | ... |

Router tightVNC Set
Running VNC at Startup

                      192.168.1.1
                      admin
                      admin
michaelPi 192.168.1.136
