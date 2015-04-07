The folks at Stack Exchange built a [monitoring tool](http://blog.serverfault.com/2013/09/05/homegrown-devops-tools-at-stack-exchange/) whose output looks like that shown below.

I want to create something similar, using PowerShell, but based on different perfmon counters. 

These counters don't require a person looking at the graph to know how much CPU, RAM, disk, or network bandwidth a system has. The idea here is simply to show whether a system is clearly overtaxed (that is, using more resources than are available to it), so as to be able to judge health over time. A system which remains overtaxed over a period of days or weeks would be a candidate for resource balancing: that is, either remove some workload, or upgrade the RAM/disk/CPU/bandwidth available to it.

The perfmon counters come from my old, old [Perfmon Top Ten Counters](http://www.itcookbook.net/blog/old-blog-entries/windows-perfmon-the-top-ten-counters) article, and might be changed at a later date.

* **Processor utilization**
  * System\Processor Queue Length - number of threads queued and waiting for time on the CPU. Divide this by the number of CPUs in the system. If the answer is less than 10, the system is most likely running well.
* **Memory utilization**
  * Memory\Pages Input/Sec - The best indicator of whether you are memory-bound, this counter shows the rate at which pages are read from disk to resolve hard page faults. In other words, the number of times the system was forced to retreive something from disk that should have been in RAM. Occasional spikes are fine, but this should generally flatline at zero.
* **Disk Utilization**
  * PhysicalDisk\Current Disk Queue Length\driveletter - this is probably the single most valuable counter to watch. It shows how many read or write requests are waiting to execute to the disk. For single disks, it should idle at 2-3 or lower, with occasional spikes being okay. For RAID arrays, divide by the number of active spindles in the array; again try for 2-3 or lower. Because a shortage of RAM will tend to beat on the disk, look closely at the Memory\Pages Input/Sec counter if disk queue lengths are high.
* **Network Utilization**
  * Network Interface\Output Queue Length\nic name - is the number of packets in queue waiting to be sent. If there is a sustained average of more than two packets in queue, you should be looking to resolve a network bottleneck.
  * Network Interface\Packets Received Errors\nic name - packet errors that kept the TCP/IP stack from delivering packets to higher layers. This value should stay low.

***

PSPerf will create the web page and update it at a settable time interval. The page will be static html; no fancy inline code. It can be placed on any web server.

![statusdashboard](http://blog.serverfault.com/files/2013/08/statusdashboardscreen-png.png)