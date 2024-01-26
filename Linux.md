# CPU / Processor  

### Check the current frequency for all cpu cores:  
`egrep "cpu MHz" /proc/cpuinfo | sort `

### Show only uniq values:  
`egrep "cpu MHz" /proc/cpuinfo | sort | uniq -c`

### View CPU values per core:    
`cd /sys/devices/system/cpu/cpu{core_number}/cpufreq`

Example:  
<code>[localhost ~]$ cd /sys/devices/system/cpu/cpu1/cpufreq/
[localhost cpufreq]$ cat base_frequency 
1400000
</code>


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

**ECHO**

The echo command will display a line of text. You can use echo to display environment variables or text you  have typed.

Display Environment Variable:  
<code>root@main-pc:~# echo $SHELL
/bin/bash
</code>

You can use Echo to output text to the terminal:  

<code>root@main-pc:~# echo This is my quote     and it will not keep my spacing
This is my quote and it will not keep my spacing
</code>

If you want to keep your spacing you can use quotes around the line:  

<code>root@main-pc:~# echo 'THIS     IS a RANDOM     SENTANCE AND IT WILL REMOVE THE SPACES     '
THIS     IS a RANDOM     SENTANCE AND IT WILL REMOVE THE SPACES
</code>

**Escape Characters**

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

You can output the echo to a file - here is an example of a basic table made with tabs and new-lines:

<code>
root@main-pc:~# echo -e "Num\tName\nDoug\t10\nJim\t21\nSarah\t23\n" > /tmp/echo_test.txt
root@main-pc:~# cat /tmp/echo_test.txt
Num     Name
Doug    10
Jim     21
Sarah   23
</code>
