1. Clone the repository
```s
git clone https://github.com/humblelad/Infinity.git
```
2. Run `install.sh` script to setup the dependencies
```sh
chmod +x install.sh
sudo ./install.sh
```
3. Create a virtual environment every time you run the app
```sh
# Tested in Python 3.6.9 venv (Pycharm)
python3 -m venv virtual
source virtual/bin/activate
```
4. Run the App
```sh
cd sysadmin
python3 -m flask run 
# Flask would start in http://127.0.0.1:5000/
```