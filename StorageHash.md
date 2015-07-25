At present, PSPerf stores all retrieved data into a hashtable, $StorageHash. From time to time, Export-CliXML is called, to write $StorageHash to disk as PSPerf.clixml.

The contents of $StorageHash are:

* _target_ (hashtable)
  * DiskQueue (hashtable)
    * _driveletter_ (arraylist)
      * value,value,value...
  * DiskFree (hashtable)
    * _driveletter_ (arraylist)
      * value,value,value...
  * CpuQueue (arraylist)
    * value, value, value...
  * MemQueue (arraylist)
    * value, value, value...
  * Events (arraylist)
    * value, value, value...
  * RebootPending (hashtable)
    * timestamp *or* $false (if reboot is pending, timestamp when first detected. if not, $false)
  * DownSince (hashtable)
    * timestamp (if target is down, timestamp when first detected. if up, this value is removed)
  * UpSince (hashtable)
    * timestamp (if target is up, time of last successful boot. if down, this value is removed)


***

_target_ is the computername of a PC to gather data from

_driveletter_ is the driveletter (or name) as retrieved via Get-Counter