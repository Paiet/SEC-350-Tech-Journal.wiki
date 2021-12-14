Pre-Setup
---------

-   Created network diagram

* * * * *

[](https://github.com/vtfox3/SEC-350-Network-Security-Controls/wiki/Detecting-FTP-attacks-with-SNORT#setting-up-srv01-as-an-ftp-server)Setting up SRV01 as an FTP server:
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------

-   Install Web Server IIS on SRV01 using Server Manager
-   Install FTP server using Server Manager
-   Install [FileZilla](https://filezilla-project.org/) to test that FTP works

* * * * *

[](https://github.com/vtfox3/SEC-350-Network-Security-Controls/wiki/Detecting-FTP-attacks-with-SNORT#installing-snort-and-peripherals)Installing SNORT and peripherals:
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------

-   Make sure you have a text editor installed
-   Install [Snort](https://github.com/vtfox3/SEC-350-Network-Security-Controls/wiki/www.snort.org) and create an account so you can install the rules that correspond with the version of Snort you're installing
-   Install [Npcap](https://github.com/vtfox3/SEC-350-Network-Security-Controls/wiki/www.nmap.org/npcap)
-   Extract and move Snort rules into the \snort\rules folder

* * * * *

[](https://github.com/vtfox3/SEC-350-Network-Security-Controls/wiki/Detecting-FTP-attacks-with-SNORT#configuring-snort)Configuring SNORT
----------------------------------------------------------------------------------------------------------------------------------------

-   Change whitelist.rules and blacklist.rules to white.list and black.list, respectively (ensure *File name extensions* is checked in File Explorer)
-   Configure the snort.conf in /snort/etc:
    -   Set *HOME_NET* (line 45) to the network's Default Gateway - in our case, *172.16.150.2*
    -   Set *EXTERNAL_NET* (line 48) to anything other than HOME_NET - in our case, *!$HOME_NET*
    -   Set *DNS_SERVERS* (line 51) to a DNS Server - in our case, *$HOME_NET*
    -   Set *whitelist* and *blacklist* to white.list and black.list locations (previously whitelist.rules and blacklist.rules)
    -   Comment out the unused modules
    -   Ensure that the forward slashes are changed to backslashes
-   Test Configuration is working with `snort -i 1 -c [snort.conf location] -T` - in our case `snort -i 1 -c C:\Snort\etc\snort.conf -T`
    -   It's quite easy to have small typos, so if this fails, just view the error, and make sure it isn't a forward slash, etc

* * * * *

[](https://github.com/vtfox3/SEC-350-Network-Security-Controls/wiki/Detecting-FTP-attacks-with-SNORT#starting-snort)Starting Snort
----------------------------------------------------------------------------------------------------------------------------------

-   Check which Snort interface to use by running `snort -W`, which will display a list of available interfaces
    -   Remember the one that doesn't say that it's disabled. Ensure that it has the correct network adapter
        -   For us, this was interface 4
    -   If there are more than one that aren't disabled, choose the one that is using the current network adapter
-   Start Snort with `snort -i [interface number from previous step] -c [location of snort.conf] -A console`
    -   OPTIONAL: If you want to have Snort print its detected traffic to a file, you can add `> [location of file you want to print to]`
        -   It will also create the file it's printing to for you
-   If you see something like the following, then it's working ![SnortConsole](https://user-images.githubusercontent.com/31867630/116829447-fd0bdf80-ab71-11eb-8ae3-9cb8d18a6ff9.PNG)

* * * * *

[](https://github.com/vtfox3/SEC-350-Network-Security-Controls/wiki/Detecting-FTP-attacks-with-SNORT#using-snort)Using Snort
----------------------------------------------------------------------------------------------------------------------------

-   Once Snort detects packets you will see one of two things
    -   Either the console will be spammed with packets, or it won't.
    -   If you don't see packets there, it is likely because you chose to output said console into a file
-   Here is what the Snort console looks like when logging packets: ![SnortConsoleLogging](https://user-images.githubusercontent.com/31867630/116829653-de5a1880-ab72-11eb-96c9-7074a30717f2.PNG)
-   If you chose to write to a file, the console will look unchanged, and the file will look like this: ![SnortTextLogging](https://user-images.githubusercontent.com/31867630/116829669-00539b00-ab73-11eb-98ff-3833e3191a7c.PNG)