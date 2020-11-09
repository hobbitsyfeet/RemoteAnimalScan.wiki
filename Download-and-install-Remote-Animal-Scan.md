1. Install Python3.7 `sudo apt-get install python3.7`
2. Clone RemoteAnimalScan `git clone https://github.com/hobbitsyfeet/RemoteAnimalScan.git`
3. Download and create a virtual environment `python3.7 -m pip install virtualenv ; python3.7 -m venv ./env37` then  `source ./env37/bin/activate`
4. Tensorflow-gpu requirement (for building grpcio) `sudo apt-get install python3.7-dev`
5. Install python packages `python -m pip install -r requirements.txt`