Today we have constructed the architecture of our project.The above attached image file shows the architecture of the project and how is it going to work.

The speaker/user gives his voice as input via mic. It is then taken in by raspberry pi 3b and authentication is done using the voice API(speech recognition platform). after the authentication recognizition of the speech is done.

The speech is converted into text and this text is taken as command. The raspberry pi is connected to relay module to which GPIO(General Purpose I/O) instructions are sent.
The python script is used to control relay.

For the web login page (in php script) is accessed through the apache server so that the speaker/user can login to access the devices.

We have created a web page for the admin/user login.It allows the user to manage the users who have logged in through the web page.
After the user login,he/she will be able to access the devices through the web page.