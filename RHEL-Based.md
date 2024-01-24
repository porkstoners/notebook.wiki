**YUM**  
YUM repo locations:  
<code>/etc/yum.repos.d</code>

Search for a package:  
<code>yum search nano.x86_64</code>

Get package details:  
<code>yum info nano.x86_64</code>

Get dependencies list:  
<code>yum deplist nano</code>

Install a Package:  
<code>sudo yum install nano</code>

Download a yum package without installing it:  
* Install yum-utils:  
<code> yum install yum-utils </code>
* Use yumdownloader to download the RPM  
<code>yum downloader nano</code>
* Download RPM and the dependencies  
<code> yum downloader --resolve nano </code>


