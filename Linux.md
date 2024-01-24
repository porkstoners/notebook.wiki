## CPU / Processor  

### Check the current frequency for all cpu cores:  
`egrep "cpu MHz" /proc/cpuinfo | sort `

### Show only uniq values:  
`egrep "cpu MHz" /proc/cpuinfo | sort | uniq -c`

### Check CPU core settings and values:    
`cd /sys/devices/system/cpu/cpu{core_number}/cpufreq`

CAT the Values to see min / max and performance modes etc:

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
