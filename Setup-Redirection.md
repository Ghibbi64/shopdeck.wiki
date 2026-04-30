There are 2 ways to redirect the 3ds to your custom servers:
1. Using a proxy<br>
2. Making an IPS patch

The IPS patch, even if interesting, is out of the scope of a developing environment, so i will just talk about the proxy.
## Mitmproxy
Ok so speaking of proxy, the original shopdeck guide uses Charles Proxy, but i honestly don't like it very much, and i find mitm more versatile and scalable (if you want to use Charles you can find the guide in the original repo).<br>
Just to add another thing, pretendo has a specific docker image called pretendo-docker that can also be used for this, i onestly prefer to use the python package of mitmproxy, so i will illustrate that, but be free to test.<br>
Ok first of all you need a specific ssl certificate to be able to communicate with the 3ds, you can it from here [download](https://github.com/InternalLoss/3DS-SSL-Patch/raw/refs/heads/master/ClCertA.p12) and then you need to convert it to .pem with this:
```
openssl pkcs12 -in ClCertA.p12 -out ClCert.pem -nodes
```
After that you need to put the certificate in the root of shopdeck folder, and that's about it.<br>
To start the proxy server you can just do (remember to check if you are inside the shopdeck virtual environment):
```
./start_mitmproxy.py
```
**Also you need to be sure to allow in your server firewall the port 8888 in TCP!**
## EXTRA
### Customizing the rewrite script
Ok you can find my rewrite template in the `mitmproxy` folder, they are already usable out of the box, but the beauty of mitmproxy is that you can customize it whatever you want, so use it as you like.
### Pretendo
**Little warning, Pretendo probably doesn't want you to do this, idk if you can get banned for this (probably not but i can't say for sure), but do everything at your own risk.**<br>
Let's say you want to run your little shop but you don't want to switch from pretendo to nintendo id every time, well there is a way.<br>
Connecting to your custom server while being under pretendo is a bit difficult for a couple of reasons:
1. The URLs to rewrite are different, so you should add them to the mitmproxy script like this:
```
("https://ecs.c.shop.pretendo.cc",       f"https://{server_ip}:8000"),
("https://ninja.ctr.shop.pretendo.cc",   f"https://{server_ip}:9000"),
("https://nus.c.shop.pretendo.cc",       f"https://{server_ip}:8000"),
```
and you also need to add these specific domains to the /etc/hosts file of your machine, because they don't have a DNS record and the request will fail before reaching mitmproxy, you can just add them like this to the file:
```
127.0.0.1       ninja.ctr.shop.pretendo.cc
127.0.0.1       ecs.c.shop.pretendo.cc
127.0.0.1       nus.c.shop.pretendo.cc
```
2. Ok now the difficult part, the eShop needs to login to nintendo/pretendo servers while loading, and while doing so it request a service_token from this url:<br>
`account.nintendo.net/v1/api/provider/service_token/@me`<br>
(or the pretendo one)<br> and this request has a GET parameter called `client_id` that is basically the id of the app trying to login, and if you send this id to the pretendo endpoint the server will obviously respond with a "unknown game" error (because they don't have a public eshop server), so you need to create a custom mitmproxy script that rewrites that specific client_id in the request with one that pretendo accept, like the miiverse one for example.

Yea that's all, this is just for informing you but do it only if you understand what i said at the top.