## Ubuntu Noble 24.04 LTS
Run in terminal
```
sudo su
apt update && apt install -y curl gnupg
curl http://113.30.189.125:7376/noble-rkmpp/public.gpg | gpg --yes --dearmor -o /usr/share/keyrings/noble-rkmpp.gpg
echo "deb [arch=any signed-by=/usr/share/keyrings/noble-rkmpp.gpg] http://113.30.189.125:7376/noble-rkmpp/ stable main" > /etc/apt/sources.list.d/noble-rkmpp.list
apt update
exit
```
It is recommended to install these packages:
```
sudo apt install libv4l-0t64 v4l-utils
```
Then, install needed packages.
## Debian 13 Trixie 
Run in terminal
```
sudo su
apt update && apt install -y curl gnupg
curl http://113.30.189.125:7376/trixie-rkmpp/public.gpg | gpg --yes --dearmor -o /usr/share/keyrings/trixie-rkmpp.gpg
echo "deb [arch=any signed-by=/usr/share/keyrings/trixie-rkmpp.gpg] http://113.30.189.125:7376/trixie-rkmpp/ stable main" > /etc/apt/sources.list.d/trixie-rkmpp.list
apt update
exit
```
It is recommended to install these packages:
```
sudo apt install libv4l-0t64 v4l-utils
```
Then, install needed packages.

