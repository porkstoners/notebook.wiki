## configure AAA auth on arista EOS ##

```
aaa authentication login default group radius local
aaa authorization exec default group radius local
radius-server host 172.20.20.1 auth-port 1812 acct-port 1813 key {{radius_key}}
```

## Radius config ##

### Install radius (ubuntu) 

update ubuntu

```
sudo apt update
sudo apt install freeradius freeradius-utils -y
```
