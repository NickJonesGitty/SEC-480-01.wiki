## Pre-Lab

_Local file inclusion_ vulnerabilities allow attackers to choose a file on the target system to display or execute.

- In the case of a poorly designed web application, such vulnerabilities could **grant attackers access to reveal the underlying source code of a page or even access arbitrary files, such as "/etc/passwd."** 

 -If the vulnerability extends to permitting the attacker to specify a remote source for inclusion, it can **enable the inclusion of remote web shells.**

## **Display File Contents**

**Requirements:**

- Active URL that accesses a poorly configured PHP file

- Poorly configured PHP Webpage

Input the path of a file after the path of the active URL

```127.0.0.1:9000/index.php?page=/etc/passwd```

## PHP -S and Python

- PHP has clamped down on enabling remote file includes.  Depending on the version and the settings in your php.ini file, this may be a possibility.  

- In this example, we've **exposed rfi.html via a Python webserver on 8000**, as well as turned the **allow_url_include flag** in PHP.ini. 

- Using a Python webserver we can **refer to local files when querying the insecure PHP.** 

The following is the PHP file created; we will refer to it in URL form: 

![image](https://github.com/NickJonesGitty/SEC-480-01/assets/71137013/637c5698-6706-4551-9ab2-55b186f5bf16)

![image](https://github.com/NickJonesGitty/SEC-480-01/assets/71137013/e3f3bd44-9ee9-4499-b075-0fb905210b12)

- As shown above, I created a custom PHP file designed to take a string (command) and execute it within the PHP webpage. 

 
