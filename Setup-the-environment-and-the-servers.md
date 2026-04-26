# Setup the environment and the servers
Ok this is relatively easy.
### Prerequisite
- Python 3.12
- uv<br>
- [mkcert](https://github.com/FiloSottile/mkcert)

***
### Shopdeck setup
Firstly you need to download the repo/clone the repo and extract it where you want to use it.<br>
After that we are gonna download all the dependencies and the correct python version:
```
uv sync
source .venv/bin/activate
```
**If you are developing** and editing the shopdeckdb model alongside my updates you should do: (if not you can skip this one)
```
python manage.py makemigrations
python manage.py makemigrations shopdeckdb
```
Now we will create the shopdeck database:
```
python manage.py migrate
```
### SSL setup
Shopdeck needs a ssl certificate to work, if you are working in a development setup you can just autogenerate the certificate right away, you can do it manually but i prefer to use mkcert (the command can vary just make sure the executable name is the one you downloaded, for the ip you can use your local one or the wan one, depends on how your setup is):
```
./mkcert-v1.4.4-linux-amd64 your_ip
```
Now you need to copy those in the root of your shopdeck folder and edit the 2 start_server script in the root to reference your pem and key-pem certificate, and change the ip address to match yours.
### Finalizing everything
Yay you finished the setup, now everything you need to do start the server is:
1. Being sure to be inside the virtual environment (there should be written (shopdeck) on the left, otherways:
```
source .venv/bin/activate
```
2. Start the servers, you can run them in 2 different terminal window or just use tmux, it's the same:
```
./start_server.sh
./start_server2.sh
```
## DONE


