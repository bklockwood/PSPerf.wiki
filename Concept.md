The folks at Stack Exchange built a [monitoring tool](http://blog.serverfault.com/2013/09/05/homegrown-devops-tools-at-stack-exchange/) that gave me some ideas. I like that it gives just one line of status for each server, showing the most critical things you need to know about a server's health: CPU usage, memory usage, network throughput. 

I want to create something similar, using PowerShell, but based on different perfmon counters. 

These counters don't require a person looking at the graph to know how much CPU, RAM, disk, or network bandwidth a system has. The idea here is simply to show whether a system is clearly overtaxed (that is, using more resources than are available to it), so as to be able to judge health over time. A system which remains overtaxed over a period of days or weeks would be a candidate for resource balancing: that is, either remove some workload, or upgrade the RAM/disk/CPU/bandwidth available to it.

The perfmon counters come from my old, old [Perfmon Top Ten Counters](http://www.itcookbook.net/blog/old-blog-entries/windows-perfmon-the-top-ten-counters) article, and might be changed at a later date.

* **Processor utilization**
  * *System\Processor Queue Length* - number of threads queued and waiting for time on the CPU. Divide this by the number of CPUs in the system. If the answer is less than 10, the system isn't CPU-bound.
* **Memory utilization**
  * *Memory\Pages Input/Sec* - The best indicator of whether you are memory-bound, this counter shows the rate at which pages are read from disk to resolve hard page faults. In other words, the number of times the system was forced to retrieve something from disk that should have been in RAM. Occasional spikes are fine, but this should generally flatline at zero.
* **Disk Utilization**
  * *PhysicalDisk\Current Disk Queue Length\driveletter* - this is probably the single most valuable counter to watch. It shows how many read or write requests are waiting to execute to the disk. For single disks, it should idle at 2-3 or lower, with occasional spikes being okay. For RAID arrays, divide by the number of active spindles in the array; again try for 2-3 or lower. Because a shortage of RAM will tend to beat on the disk, look closely at the Memory\Pages Input/Sec counter if disk queue lengths are high.
* **Network Utilization**
  * *Network Interface\Output Queue Length\nic name* - is the number of packets in queue waiting to be sent. If there is a sustained average of more than two packets in queue, you should be looking to resolve a network bottleneck.
  * *Network Interface\Packets Received Errors\nic name* - packet errors that kept the TCP/IP stack from delivering packets to higher layers. This value should stay low.

***

PSPerf will create the web page and update it at a settable time interval. It can be placed on any web server.

Here's a simple mockup of the end product I am looking for:
![statusdashboard](http://i.imgur.com/mrBsX2J.png)

The graphs tell a story. Each graph-line shows the last 24 hours of operation for that server; performance is checked every 5 minutes. As you look at this graph, it's important to remember that this is **not** like the %cpu counter. A CPU at 99% utilization with a queue length of 0 is fine; it's handling all the work it is given, as the work comes in. No work is lining up and waiting while the CPU is busy with other tasks. Conversely, CPU queues higher than 10 signify a lot of work sitting around waiting for the CPU.

All graphs on this page work like that. When any line to comes up off the "floor" of the graph, that resource is literally overloaded. It's being asked to do more work than it can instantly do, so there is a *queue* of work items waiting to be serviced by the resource. 

Ideally all graphs would flatline at the bottom all the time, showing that no resource is being asked to work harder than it can, creating 'wait states' for whatever services run on this server. But of course the real world never seems to work that way! It's just like the supermarket: sometimes you walk right up to a cash register where the checker had no other customers and can instantly serve you. Other times, you wait awhile in line before you can pay for your groceries. As system administrators, it's our goal to have short lines waiting to be served by the CPU, memory, and disk resources in a server. But money is not infinite, as we can't always over-provision our servers, so graphs get spiky.

So what story is this graph telling us? 

The **Gilligan** server is doing OK on CPU, but its mem and disk1 graphs are 'flat-topped', or pegged at maximum most of the time. This server has too little RAM for its current workload, and is thrashing disk1 as it constantly pages things in from virtual memory to hot RAM. Gilligan's name has been highlighted in orange to show he's in trouble.

**Skipper's** cpu, mem, and disk2 graphs look fine, but disk1 is moderately overloaded most of the time. It would be a good idea to find out why, and either get a faster disk or find some way to reduce load on the disk.

**MaryAnn* is going great most of the time. A few spikes of hard work here and there, but most of the time all of her graphs stay at floor level. This is how a good-running server should look.

**Ginger** has relatively low CPU queues and memory page-ins, but both disks are moderately overloaded most of the time.

**Professor** is greatly overloading all of his resources much of the time. 

 **MrHowell** is in great shape all the time. It's nice to be rich and have everything you need.