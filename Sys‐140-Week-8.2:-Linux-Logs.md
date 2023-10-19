**Systems Fundamentals**
<br>**Linux Logs**

<br>What is bash and how is it used?
<br>Bash is a type of shell that allows users to directly control their operating system from the terminal. Bash is essentially an alternative to the graphical user interface, or GUI, shell. The GUI shell has users control their operating system with menus and a desktop while the bash shell has all controls coming from commands typed in the terminal. Furthermore, a bash script is a text file that has a series of commands that can be run by the operating system. This lab utilized a bash script to run a curl command five times. To do so, I ran the command "nano intruder.bash". "Nano" opens up the file, "intruder" is the name of the new bash script, and ".bash" is what indicates that the file named intruder is a bash script. Once in the bash script, I pasted the command "curl 192.168.l.33/helloworld.html" five times. Back in the terminal, by running "bash intruder.bash", I as able to run the commands that were inside the bash script. My web page displayed five times in the terminal.

<br>What is curl and how is it used?
<br>Curl, or Client URL, is a tool that can be installed into the terminal or command line that allows a user to access HTTP requests without the use of a web browser. In this lab, I used curl to get access to my own web page within the terminal. Firstly, to install curl, use the command "apt-get install curl". By using the command "curl 192.168.l.33/helloworld.html", the contents of my web page showed up in the following lines of the terminal. Curl can be used with other web pages by typing "curl" with the URL to the web page following after. Curl has other functions outside of what was covered in this lab. For instance, curl can be used to download a file to a user's local system if a URL provided leads to a file. A long list of commands involving curl can be found here: https://phoenixnap.com/kb/curl-command#:~:text=curl%20(short%20for%20%22Client%20URL,client%2Dside%20URL%20transfer%20library.

<br>Where are apache2 logs and what do they record?
<br>Apache2 logs are 

<br>How can scripting (bash scripts) help analyze apache2 logs?
<br>

<br>What are some of the open source apache log analysis tools? Introduce a few and discuss their features.
<br>One open source apache log analysis tool is the Elastic Stack. This tool is part of the ELK stack and allows for apache logs to be parsed and analyzed. A large amount of logs can be managed with ease and critical data can be seen (who the users are, how they are accessing, and when they are doing so). The basic version of this tool is free but the features can be limited. Another open source apache log analysis tool is GoAccess. GoAccess is a log manager that has the ability to analyze apache logs. This tool can be used on a browser or in a terminal. The dashboard is GoAccess is quite detailed and has customizable colors to suit user preference. It is very fast and works in real-time when analyzing logs. A final open source apache log analysis tool is http Logs Viewer, formally known as Apache Logs Viewer. This tools enables users to analyze and monitor server logs, including apache logs. Moreover, it works with IP addresses, uses user-friendly data charts, and works well for geographical analysis ("Top Apache Log," 2020).

<br>Resources:
<br>*Top apache log analyzer tools (free and paid): Tek-Tools. TekTools*. (2020, October 27). https://www.tek-tools.com/cloud/top-apache-log-analyzer-tools 