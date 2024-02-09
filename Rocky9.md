### - Install Chrome on Rocky9 ###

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

### - Install VSCode on Rocky9 ###

Update your system
```
sudo dnf upgrade --refresh
```
Add the Microsoft GPG key (used to authenticate the packages):
```
sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc
```
Create vscode.repo file in /etc/yum.repos.d
```
sudo sh -c 'echo -e "[code]\nname=Visual Studio Code\nbaseurl=https://packages.microsoft.com/yumrepos/vscode\nenabled=1\ngpgcheck=1\ngpgkey=https://packages.microsoft.com/keys/microsoft.asc" > /etc/yum.repos.d/vscode.repo'
```
Check for updates
```
dnf check-update
```
Install latest stable build via DNF
```
sudo dnf install code
```
Install insider build
```
sudo dnf install code-insiders
```
Run by either typing code in a terminal or via the desktop shortcut
