## configure AAA auth on arista EOS ##

```
aaa authentication login default group radius local
aaa authorization exec default group radius local
radius-server host 172.20.20.1 auth-port 1812 acct-port 1813 key {{radius_key}}
```

## Radius config ##

### Install radius (ubuntu) 

### update ubuntu and install free radius

```
sudo apt update
sudo apt install freeradius freeradius-utils -y
```

### Configure FreeRADIUS to Use Local Users

#### Edit the clients.conf File
This file defines which clients (like your Arista switch) are allowed to communicate with the FreeRADIUS server.

```
sudo nano /etc/freeradius/3.0/clients.conf
```

```
client arista_switch {
    ipaddr = <ARISTA_SWITCH_IP>   # Replace with the IP address of your Arista switch
    secret = your_shared_secret    # Shared secret for authentication
    shortname = arista
}
```

* Replace <ARISTA_SWITCH_IP> with the IP address of your Arista switch.
* Set secret to a shared secret you will also configure on your Arista switch for RADIUS.

Edit the users file to define usernames and passwords for local authentication.

```
sudo nano /etc/freeradius/3.0/users
```

```
# Define local users for RADIUS authentication
testuser Cleartext-Password := "password123"
    Service-Type = NAS-Prompt-User,
    Cisco-AVPair := "shell:priv-lvl=15"
```

```
sudo systemctl restart freeradius
```

```
radtest testuser password123 127.0.0.1 0 your_shared_secret
```

### enable logging
```
sudo tail -f /var/log/freeradius/radius.log
```
