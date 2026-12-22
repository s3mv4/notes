# Connect to University WiFi WPA2 Enterprise
## Create connection
```
To create the connection simply paste this command:
$ nmcli connection add type wifi con-name "TU/e" ifname wlp113s0f0 ssid "tue-wpa2" \
        wifi-sec.key-mgmt wpa-eap \
        802-1x.eap peap \
        802-1x.phase2-auth mschapv2 \
        802-1x.identity "email" \
        802-1x.password 'password' \
        802-1x.system-ca-certs yes
```
Obviously replace email and password by your email and password.
## Bring the connection up
```$ nmcli connection up "TU/e"```
