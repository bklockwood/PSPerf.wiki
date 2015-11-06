PSPerf is configured via an old-school [ini file](https://en.wikipedia.org/wiki/INI_file).
* Each section is delineated by square brackets.
* Each key is all text from beginning of line to the equality sign (=)
* Each value is the data after the equality sign.
* Any line beginning with a semicolon (;) is a comment. Comments must be on their own line.

Here's a brief annotated example.

````
[files] 
htmlfile=C:\Users\bryanda\PSPerf.html
; htmlfile is the full path to the output html file (final web page)
datafile=C:\Users\bryanda\datastore.clixml
; datafile is the full path the file where PSPerf stores data. Must be *.clixml

[defaults]
; each polled target will use these defaults, unless the target has its own section with different values
disks=C:
; above are the disks to check. comma separated, no quotes.


[targets]
; the 'targets' section lists each Windows system to collect data from
; each line is a computername, followed by equality sign, followed by nothing.
computer1=
computer6=

[computer6]
; this optional section includes non-default settings for the target PC named 'computer6'
disks=C:,D:
username=computer6\Bob
securestring=01000000d08c9ddf0115d1118c7a00c04fc297eb01000000b862ba9480f676429c23a37be0c662f90000000002000000000010660000000100002000000084fcc7f2ac210466e285257d5900f87724589c95964b05f8912a25358ff6b981000000000e800000000200002000000094f83768cf2d6ccb96c9f355966fc67ce0ff49546b8d90e2b101bf2cecfab8c520000000ec45d72b07c977ab76b5ee90c7e6e4c0c4df2c05a34f3c8c31b58f39b10deb104000000047028ae3d2451e97de9f9cf20bc236f37130cb49406aa1b927d176b77fb920985265785fc489ee104eb4168c6bc0f4a3cd7f95e76b858ea454236b5dafd839b6
