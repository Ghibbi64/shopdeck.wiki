# Setup Redirection
There 2 ways to redirect the 3ds to your custom servers:
1. Using a proxy<br>
2. Making an IPS patch

The IPS patch, even if interesting, is out of the scope of a developing environment, so i will just talk about the proxy.
## Mitmproxy
Ok so speaking of proxy, the original shopdeck guide uses Charles Proxy, but i onestly don't like it very much, and i find mitm more versatile and scalable (if you want to use Charles you can find the guide in the original repo).<br>
Ok first of all you need a specific ssl certificate to be able to communicate with the 3ds, so first [download](https://github.com/InternalLoss/3DS-SSL-Patch/raw/refs/heads/master/ClCertA.p12) this and then you need to convert it to pem format with this:
```
openssl pkcs12 -in CICertA.p12 -out CICert.pem -nodes
```
After that you need to put the certificate in the root of shopdeck folder, and that's about it.
To start the proxy server you can just do (remember to check if you are inside the shopdeck virtual environment):
```
./start_mitmproxy.py
```
### EXTRA - Customizing the rewrite script