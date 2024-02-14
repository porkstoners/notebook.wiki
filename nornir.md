
## Nornir  ##

### Overview 

<table><tr><td>
Nornir is a network focused automation framework written in Python. It offers intergration with
popular plugins such as napalm, netmiko, scrapli. For a full list and documentation see the wiki.
Below are links to the nornir.tech site and useful plugin links.
</td></tr></table>

### Documentation 
 * [Nornir.tech - Documentation](https://nornir.readthedocs.io/en/latest/)
 * [Nornir.tech - Plugins](https://nornir.tech/nornir/plugins/)
 ** - [Nornir-scrapli](https://github.com/scrapli/nornir_scrapli)
 ** - [Nornir-cli](https://github.com/timeforplanb123/nornir_cli)


### Getting Started 

*Create a virtual Environment (venv)* 

```
python3 -m venv ./.venv && source .venv/bin/activate 
```
*Create the requirements file from the packages below*

```
vi requirements.txt 
```
*Copy the below packages to your file*

```
anyio==4.2.0
bcrypt==4.1.2
certifi==2024.2.2
cffi==1.16.0
charset-normalizer==3.3.2
click==8.1.7
colorama==0.4.6
cryptography==42.0.2
et-xmlfile==1.1.0
future==0.18.3
h11==0.14.0
httpcore==0.17.3
httpx==0.24.1
idna==3.6
Jinja2==3.1.3
junos-eznc==2.7.0
lxml==4.9.4
MarkupSafe==2.1.5
mypy-extensions==1.0.0
napalm==4.1.0
ncclient==0.6.15
netaddr==1.0.0
netmiko==4.1.2
netutils==1.6.0
nornir==3.4.1
nornir-f5==0.6.1
nornir-http==0.1.3
nornir-jinja2==0.2.0
nornir-napalm==0.4.0
nornir-netbox==0.3.0
nornir-netconf==2.0.0
nornir-netmiko==1.0.0
nornir-paramiko==0.2.0
nornir-pyez==0.2.8
nornir-pyxl==1.0.1
nornir-routeros==0.6.0
nornir-scrapli==2023.7.30
nornir-utils==0.2.0
nornir_cli==1.3.0
ntc_templates==4.3.0
openpyxl==3.1.2
packaging==23.2
paramiko==2.12.0
pycparser==2.21
pyeapi==1.0.2
PyNaCl==1.5.0
pyparsing==3.1.1
pyserial==3.5
PyYAML==6.0.1
requests==2.31.0
requests-toolbelt==0.10.1
RouterOS-api==0.17.0
ruamel.yaml==0.18.6
ruamel.yaml.clib==0.2.8
scp==0.13.6
scrapli==2023.7.30
scrapli-community==2023.7.30
scrapli-netconf==2023.7.30
scrapli_cfg==2024.1.30
six==1.16.0
sniffio==1.3.0
tenacity==8.2.3
textfsm==1.1.2
tqdm==4.66.2
transitions==0.9.0
ttp==0.9.5
ttp-templates==0.3.6
typing_extensions==4.9.0
urllib3==1.26.18
xmltodict==0.12.0
yamlordereddictloader==0.4.2
```

*Install packages from pip*

```
pip install -r requirements.txt
```

