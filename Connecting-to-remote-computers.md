PSPerf obviously needs to connect to other computers. 

**PSPerf and remote computer in same AD domain**

As long as PSRemoting is [enabled](https://technet.microsoft.com/en-us/library/hh849694.aspx) and you are running PSPerf from an account that is allowed access to the remote computer, you should be OK.

**Remote computer in different domain (or no domain)**

This is a little trickier. (more coming)

[Working with Passwords, Secure Strings and Credentials in Windows PowerShell](http://social.technet.microsoft.com/wiki/contents/articles/4546.working-with-passwords-secure-strings-and-credentials-in-windows-powershell.aspx#Create_PSCredentials)
[Remoting Week: Non-Domain Remoting](http://blogs.technet.com/b/heyscriptingguy/archive/2013/11/29/remoting-week-non-domain-remoting.aspx)