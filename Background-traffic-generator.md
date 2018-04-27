Background traffic generator
liqun@outlook.com
2018-4-17

Requirement
After we build a virtual network, we need background traffic generator, or there is no network traffic in the network if we don’t use it.

PyTgen
We found a similar open source project at https://github.com/reissmann/PyTgen. 
‘PyTgen is a Traffic Generator written in Python

This program can be used to generate different kinds of network traffic. A
configuration file lets you define types of traffic that will be generated
periodically in a given timeframe.

Supported types of traffic are:
  ping		-	Ping times to some location
  http(s)	-	Fetch a website
  ftp(s)	-	Upload and download a file
  smtp		-	Send an email of random size
  copy		-	Copy a file or directory to or from a nfs or smb share
  ssh     -	Open an ssh connection and issue commands
  sftp		-	Transfer files via sftp
  telnet  - Open a telnet connection and issue commands
  xmpp    - Connect via xmpp and send messages
  reboot	-	Reboot the local machine
’
    The problem is PyTgen only randomly click the link. The realistic behavior is surf the web and click some links on the page and follow the new page continue the surfing. So we find another project  https://github.com/ecapuano/web-traffic-generator . 
‘ Just a simple (poorly written) Python script that aimlessly "browses" the internet by starting at pre-defined rootURLs and randomly "clicking" links on pages until the pre-defined clickDepth is met. ’
Find more URLs on the web page
The core change is the pattern.
	pattern=r"(?:href\=\")(https?:\/\/[^\"]+)(?:\")"
	pattern=r"(?:href\=\")(https?:\/\/[^\"]+|(?:\/?\/)[^\"]+|(?:\?)[^\"]+)(?:\")"
The method finds more URLs and faster than BeautifulSoup which analysis html and builds up the DOM and gets the links.

And we add width feature which click width links on the web page.

Integrate surfweb to PyTgen
The main change is 
            '''
            try:
                for __ in range(int(random.random() * 10 + 1)):
                  response = urllib2.urlopen(url)
To:
            self.surf_web.browse_url(url)

Get popular sites
We found a project https://github.com/inspace/alexa-topsites .
This is a old project and the source code does not work already. I make a little change to make it work again.


Usage
First, we need define a hostname.py under the configs\ directory for very server on which you want run the script. There are some example config files under configs directory.
See config.example.py for a more detailed description of the generators as
well as configuration examples.





