## configure AAA auth on arista EOS ##

```
aaa authentication login default group radius local
aaa authorization exec default group radius local
radius-server host 172.20.20.1 auth-port 1812 acct-port 1813 key {{radius_key}}
```

## Radius config ##

### Install radius (ubuntu) 

update ubuntu and install free radius

```
sudo apt update
sudo apt install freeradius freeradius-utils -y
```

. Configure FreeRADIUS to Use Local Users
Next, we’ll configure FreeRADIUS to authenticate using locally defined users.

a. Edit the clients.conf File
This file defines which clients (like your Arista switch) are allowed to communicate with the FreeRADIUS server.

Open clients.conf with your preferred editor:
