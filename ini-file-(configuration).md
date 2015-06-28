PSPerf is configured via an old-school [ini file](https://en.wikipedia.org/wiki/INI_file).
* Each section is delineated by square brackets.
* Each key is all text from beginning of line to the equality sign (=)
* Each value is the data after the equality sign.
* Any line beginning with a pound sign (#) is a comment. Comments must be on their own line.

Here's a brief annotated example.

````
[files] 
htmlfile=htmlfile=C:\Users\bryanda\PSPerf.html
# htmlfile is the full path to the output html file (final web page)
datafile=C:\Users\bryanda\datastore.clixml
# datafile is the full path the file where PSPerf stores data. Must be *.clixml

[defaults]
# each polled target will use these defaults, unless the target has its own section with different values
counters='\System\Processor Queue Length','\Memory\Pages Input/Sec','\LogicalDisk(*)\Avg. Disk Queue Length'
#the perfmon counters to read. comma separated, each enclosed in single quotes.
cpuqueue=20
pagespersec=200
username="bobdole"
password="somepassword"

[targets]
# the 'targets' section lists each Windows system to collect data from
# each line is a computername, followed by equality sign, followed by nothing.
computer1=
computer6=

[computer6]
# this optional section includes non-default settings for the target PC named 'computer6'
username="joebiden"
password="monkeybusiness"