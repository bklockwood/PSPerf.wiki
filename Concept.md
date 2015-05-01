The folks at Stack Exchange built a [monitoring tool](http://blog.serverfault.com/2013/09/05/homegrown-devops-tools-at-stack-exchange/) that gave me some ideas. I like that it gives just one line of status for each server, showing the most critical things you need to know about a server's health: CPU usage, memory usage, network throughput. 

I want to create something similar, using PowerShell, but based on different perfmon counters - the ones from my old, old [Perfmon Top Ten Counters](http://www.itcookbook.net/blog/old-blog-entries/windows-perfmon-the-top-ten-counters) article.

These counters don't require a person looking at the graph to know how much CPU, RAM, disk, or network bandwidth a system has. The idea here is simply to show whether a system is clearly overtaxed (that is, using more resources than are available to it), so as to be able to judge health over time. A system which remains overtaxed over a period of days or weeks would be a candidate for resource balancing: that is, either remove some workload, or upgrade the RAM/disk/CPU/bandwidth available to it.

***

PSPerf will create the web page and update it at a settable time interval. It can be placed on any web server that PowerShell can write a file to.

Here's a simple mockup (using random, generated data) of the end product I am looking to build:
![psperf](http://i.imgur.com/BtBWvtj.png)

The graphs tell a story. Each graph-line shows the last 24 hours of operation for that server; performance is checked every 5 minutes. As you look at this graph, it's important to remember that this is **not** like the %cpu counter. A CPU at 99% utilization with a queue length of 0 is fine; it's handling all the work it is given, as the work comes in. No work is lining up and waiting while the CPU is busy with other tasks. Conversely, CPU queues higher than 10 signify a lot of work sitting around waiting for the CPU.

All graphs on this page work like that. ***When any line to comes up from the "floor" of the graph, that resource is literally overloaded.*** It's being asked to do more work than it can instantly do, so there is a *queue* of work items waiting to be serviced by the resource. 

Ideally all graphs would flatline at the bottom all the time, showing that no resource is being asked to work harder than it can, creating 'wait states' for whatever services run on this server. But of course the real world never seems to work that way! It's just like the supermarket: sometimes you walk right up to a cash register where the checker had no other customers and can instantly serve you. Other times, you wait awhile in line before you can pay for your groceries. As system administrators, it's our goal to have short lines waiting to be served by the CPU, memory, and disk resources in a server. But money is not infinite, as we can't always over-provision our servers, so graphs get spiky.

So what story is this graph telling us? 

The **Gilligan** server is doing OK on CPU, but its mem and disk1 graphs are 'flat-topped', or pegged at maximum most of the time. This server has too little RAM for its current workload, and is thrashing disk1 as it constantly pages things in from virtual memory to hot RAM. Gilligan's name has been highlighted in orange to show he's in trouble. He doesn't have a second hard drive, so that column is empty.

**Skipper's** cpu, mem, and disk2 graphs look fine, but disk1 is moderately overloaded most of the time. It would be a good idea to find out why, and either get a faster disk or find some way to reduce load on the disk.

**MaryAnn** is going great most of the time. A few spikes of hard work here and there, but most of the time all of her graphs stay at floor level. This is how a good-running server should look.

**Ginger** has relatively low CPU queues and memory page-ins, but both disks are moderately overloaded most of the time.

**Professor** is greatly overloading all of his resources much of the time. 

**MrHowell** is in great shape all the time. It's nice to be rich and have everything you need.

**MrsHowell** was in even better shape until she went offline 20 minutes ago. Her name has turned red and her highlighting black to signify that she is currently offline.

***
When I get the above working well, there are a few more things I'd like to chart for each server:

* Disk space used. Bar chart with wide bars, each 0-100%. And a number showing GB free.
* Event log errors. Probably a line graph showing number of errors combined from the System and Application graphs.
* Downtime. Simple bar chart. Red below baseline when offline, green above baseline when online.
* Show whether "reboot needed"
* Show number of outstanding Windows Updates.
