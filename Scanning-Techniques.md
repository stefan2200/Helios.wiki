This document will guide you through the various scanning options Helios has to offer.

**Passive Detection**

Passive detection scripts will be invoked right after the crawling process. 
They will analyse the response from all seen pages and detect features like Source Code Disclosure or Exposed Software Versions.

**File-system Detection**

FS scripts will be invoked before the crawler (pre-crawl) and are used to detect common directories like /admin/ or /cgi-bin/.
The results of these scripts will be automatically put in the crawler queue.

**Advanced Pre-Crawler Detection**

These scripts are also invoked during the pre-crawl stage and are meant for some basic enumeration.

Some examples are parsing the robots.txt and sitemap.xml files.

**Scanner**

The scanner module uses configurable JSON files to detect various vulnerabilities. 
Also the passive detection scripts will be executed on the crawler output.

Scan options can be supplied to only check for _passive_, _fs_ and _active _vulnerabilities.

**Advanced Post-Crawler Scripts**

The advanced scripts are configurable files that look for common vulnerabilities like backup files and shellshock but offer also more advanced techniques for the detection of Time/Boolean based SQL injections or Stored Cross-Site-Scripting.

By default scripts that can cause disruptions like Time Based SQLi payloads and Stored Cross-Site-Scripting are disabled.
This can be disabled by running the script with "--options all".

**CMS Scripts**

CMS Scripts are derived of Web Application scripts that required a little more logic.
They allow advanced detection of plugins and vulnerabilities and feature their own update system.

**Web Application Scripts**

This module allows the detection of various web application technologies.
In addition to common CMS systems these scripts also scan for other installed software packages.

Version detection will be applied and referenced to a database of CVE entries.

This script requires manual updating!

**MSF**

This module can automatically detect software and run Metasploit modules against it. It does require msfrpc to be installed but luckily this is default on the Kali Linux distro.

By default this module is disabled since it requires the target to allow bind-shells or forces you to port-forward a large range of ports.

