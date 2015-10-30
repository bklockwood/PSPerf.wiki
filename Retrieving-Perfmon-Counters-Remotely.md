_(this is no longer relevant to PSPerf but I'm leaving it here because ... because)_

Powershell's Get-Counter command works remotely, but does **not** include the ability to specify credentials. An [issue](https://connect.microsoft.com/PowerShell/Feedback/Details/559580) has been filed about this, but it's 5 years old with no activity. Through trial and error I discovered that it's not using [wsman](http://en.wikipedia.org/wiki/WS-Management) for connection.

Consider the experiment below. You're looking at Powershell running under a nonadmin account on a nondomain machine. It is trying to retreive perfmon counters from s2, which has membership in an ActiveDirectory domain.

![powershell screenshot](http://i.imgur.com/B9nBAbM.png)

From this I conclude that Get-Counter relies on the ability to build an authenticated SMB session to the remote host.

I have not located much documentation on how perfmon counters are remotely retrieved, or permissions required. Please add more below if you find it!

* [Permissions required for remote perfmon](http://testingreflections.com/node/1032)
* [KB article 164018 on controlling remote access to perfmon](https://support2.microsoft.com/default.aspx?scid=kb;en-us;164018)