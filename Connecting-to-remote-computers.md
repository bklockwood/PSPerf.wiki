PSPerf obviously needs to connect to other computers. It does so via [PowerShell Remoting](https://digital-forensics.sans.org/blog/2013/09/03/the-power-of-powershell-remoting).

**PSPerf and remote computer in same AD domain**

As long as PSRemoting is [enabled](https://technet.microsoft.com/en-us/library/hh849694.aspx) and you are running PSPerf from an account that is allowed admin access to the remote computer, you should be OK.

**Remote computer in different domain (or no domain)**

This is a little trickier. Consider this simple network:

![Simplest network in the world!](http://i.imgur.com/uwnx3wc.png)

These two PCs are standalone: neither belongs to a domain. For Joe-PC to execute commands on Bob-PC, the following is required:

1. Network connectivity between the two.
1. PSRemoting [enabled](https://technet.microsoft.com/en-us/library/hh849694.aspx) on both PCs.
1. Joe-PC must possess administrative credentials for Bob-PC.
1. Bob-PC must be listed in Joe-PC's TrustedHosts.

If these four conditions are not met, a PowerShell Remoting Session (pssession) cannot be initiated from Joe-PC to Bob-PC. I've written the function 'Test-PsRemoting' to test whether these conditions have been met; here's what it looks like:

![Test-PsRemoting](http://i.imgur.com/R0NYoRf.png)

(write more: how to actually configure PsPerf to poll a system outside its domain, using PsPerfCred's _Add-PSCredText_ function and adding that system to TrustedHosts. )


### A few references
* [Working with Passwords, Secure Strings and Credentials in Windows PowerShell](http://social.technet.microsoft.com/wiki/contents/articles/4546.working-with-passwords-secure-strings-and-credentials-in-windows-powershell.aspx#Create_PSCredentials)
* [Remoting Week: Non-Domain Remoting](http://blogs.technet.com/b/heyscriptingguy/archive/2013/11/29/remoting-week-non-domain-remoting.aspx)
* [Administrator's Guide to Powershell Remoting](http://powershell.com/cs/media/p/7257.aspx)
* [about_Remote_Troubleshooting](https://technet.microsoft.com/en-us/library/hh847850.aspx)
