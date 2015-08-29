This is just a list of links & notes I'm keeping handy as I write PSPerf. 

Nothing here is very salient to the reader who is browsing for information on how to use PSPerf, or whether it is fit to use in your own environments.
***
test server is s1



* [jQuery Sparklines](http://omnipotent.net/jquery.sparkline/#s-about) built by Splunk. It's what I'm using. There is a [github repo](https://github.com/gwatts/jquery.sparkline). [jsdelivr]
(http://www.jsdelivr.com/#!jquery.sparkline)
  * I am using the FortesSolutions [fork](https://github.com/FortesSolutions/jquery.sparkline), though, because stacked graphs work better. [See issue #19](https://github.com/bklockwood/PSPerf/issues/19)
* [jQuery](http://jquery.com/) is needed by the sparkline builder. [jsdelivr](http://www.jsdelivr.com/#!jquery)
* [JavaScript symbols](http://stackoverflow.com/questions/9549780/what-does-this-symbol-mean-in-javascript)
* Oliver Lipkau's excellent [Psini](https://github.com/lipkau/PsIni)
* [rrdtool and powershell](http://jume.nl/articles/vsphere/3-using-rrdtool-and-powershell-to-plot-performance-graphs) might be a good idea for keeping longer-term data. Or I might just build a page for each server, put a table on that page, and build a table that has one line per day of server history.
* [perf counters on non-English systems](http://www.powershellmagazine.com/2013/07/19/querying-performance-counters-from-powershell/)
* need some links for troubleshooting remote perfmon issues.
 * [Permissions required for remote perfmon](http://testingreflections.com/node/1032)
 * [KB article on controlling remote access to perfmon](https://support2.microsoft.com/default.aspx?scid=kb;en-us;164018)
* Don Jones' free ebook on [Creating HTML reports in PowerShell](https://www.penflip.com/powershellorg/creating-html-reports-in-powershell)
* SurlyAdmin on [creating html reports](http://thesurlyadmin.com/2013/01/21/how-to-create-html-reports/) from PS
* [CommonMark](http://commonmark.org/) [markdown-it](https://github.com/markdown-it/markdown-it) for potential web-based editing of config file. [jsdelivr](http://www.jsdelivr.com/#!markdown-it)
* [StackExchange statusdashboard](http://blog.serverfault.com/files/2013/08/statusdashboardscreen-png.png) inspired me.
* [Using Network Monitor to View Trace ETL Files](https://technet.microsoft.com/en-us/library/ee918707(v=ws.10).aspx)