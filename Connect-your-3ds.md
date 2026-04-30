This is the last step and it's pretty easy.<br>
To connect your 3ds to the proxy you need to go to **System Settings -> internet settings -> then select your connection you want to use and edit the settings of that -> select proxy and click yes -> and use these settings:**
- IP: **your mitmproxy server IP** (can be in LAN or WAN depending on your setup)
- PORT: **8888** (this is the standard for mitmproxy but you can change that)

***
## Using mitmweb interface

If you are using mitmweb (it's the default in my script) you can check if the 3ds is actually connecting correctly to the proxy, just connect to `http://yourmitmip:8081` in your pc, here you can see all the connections that the proxy receives, it's very useful for debugging and developing.<br> 
If you do a connection test on the 3ds you will see a request appearing on screen, if not there is some problem.
### Troubleshooting
If you can't connect to the mitmweb interface and you are sure the server is on, you probably need to allow the port 8081 in the firewall of the server.
