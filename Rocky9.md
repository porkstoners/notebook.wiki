### Install Chrome on Rocky9 ###

Import Google signed GPG key
```
     wget https://dl.google.com/linux/linux_signing_key.pub
     sudo rpm --import linux_signing_key.pub
```
If you get an error importing the key run the below - if you don't you can ignore 
```
     sudo update-crypto-policies --set DEFAULT:SHA1
     sudo rpm --import linux_signing_key.pub
     sudo update-crypto-policies --set DEFAULT
```   

Download the chrome .rpm 
```
  wget https://dl.google.com/linux/direct/google-chrome-stable_current_x86_64.rpm
```  
Install the package using the dnf local install 

```
sudo dnf localinstall google-chrome-stable_current_x86_64.rpm
```