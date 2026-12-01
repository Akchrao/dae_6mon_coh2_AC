# 3. The SIEM That Filled the Disk

**Context:** running a Wazuh 4.9.2 single-node lab in Docker for Security Operations Center 1 and Security Monitoring 1.

**What happened:** free disk space on my Mac dropped below 1 GB. Wazuh's vulnerability detector, enabled by default, had
downloaded about 18.6 GB of vulnerability data that this lab did not need.

**Fix:** I disabled the vulnerability detector in the Wazuh manager configuration, deleted its cache and reclaimed the
space inside the Docker virtual machine, bringing free space back to about 20 GB. I now check free space before large builds.

**Lesson:** check what a tool switches on by default, and size the lab for the job it actually has to do.
