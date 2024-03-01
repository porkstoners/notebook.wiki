# Table of Contents
[Hardware](https://github.com/porkstoners/notebook/wiki/linux-general#cpu--processor)

[Text](link)

[Text](link)

[Text](link)


###  Hardware 

##### LSHW 

lshw lets you see details about hardware in your device, it defines hardware into classes 

  - Classes:
  	- System
  	- Bus
  	- Memory
  	- Network
  	- Storage

List all hardware

```
lshw
```

Choose output format for returned data
 - json
 - html
 - xml

```
lshw -json
lshw -html
lshw -xml
```

Output an shorten version of the hardware list

```
lshw -short
```

 - Show device Bus information:

```
lshw -businfo
```

#### CPU

Check stats about your CPU   

### - Check the current frequency for all cpu cores:  
```bash
egrep "cpu MHz" /proc/cpuinfo | sort 
```

```bash
egrep "cpu MHz" /proc/cpuinfo | sort | uniq -c
```

### - View CPU values per core:    
```bash
cd /sys/devices/system/cpu/cpu{core_number}/cpufreq
```

Example:  
```bash
cd /sys/devices/system/cpu/cpu1/cpufreq/ && cat base_frequency 
```


*Example cpufreq defaults*
<pre>
├── affected_cpus  
├── base_frequency  
├── cpuinfo_max_freq  
├── cpuinfo_min_freq  
├── cpuinfo_transition_latency  
├── energy_performance_available_preferences  
├── energy_performance_preference  
├── related_cpus  
├── scaling_available_governors  
├── scaling_cur_freq  
├── scaling_driver  
├── scaling_governor  
├── scaling_max_freq  
├── scaling_min_freq  
└── scaling_setspeed  
</pre>

# ECHO

The echo command will display a line of text. You can use echo to display environment variables or text you  have typed.

Display Environment Variable:  
```bash
echo $SHELL
```
You can use Echo to output text to the terminal:  

```bash
root@main-pc:~# echo This is my quote     and it will not keep my spacing
This is my quote and it will not keep my spacing
```

If you want to keep your spacing you can use quotes around the line:  

```bash
root@main-pc:~# echo 'THIS     IS a RANDOM     SENTANCE AND IT WILL REMOVE THE SPACES     '
THIS     IS a RANDOM     SENTANCE AND IT WILL REMOVE THE SPACES
```

**Escape Characters**

```bash
If -e is in effect, the following sequences are recognized:

       \\     backslash
       \a     alert (BEL)
       \b     backspace
       \c     produce no further output
       \e     escape
       \f     form feed
       \n     new line
       \r     carriage return
       \t     horizontal tab
       \v     vertical tab
```

You can output the echo to a file - here is an example of a basic table made with tabs and new-lines:

```bash
root@main-pc:~# echo -e "Num\tName\nDoug\t10\nJim\t21\nSarah\t23\n" > /tmp/echo_test.txt
root@main-pc:~# cat /tmp/echo_test.txt
Num     Name
Doug    10
Jim     21
Sarah   23
```

# ENV - Command
An environment variable tracks a system specific variable. An example of this would be 
<pre>
$SHELL - current shell 
$HOSTNAME - Hostname of the host
$UID - Uid for the current user
</pre>

You can get all the current exported environment variable by using the env command:
* Exported variables are those with active values
```bash
root@main-pc:~# env
SHELL=/bin/bash
WSL2_GUI_APPS_ENABLED=1
WSL_DISTRO_NAME=Ubuntu-20.04
WT_SESSION=0aeb5a3a-c65b-4ba3-8914-02a211db5db7
NAME=main-pc
PWD=/root
LOGNAME=root
HOME=/root
(..)
```
