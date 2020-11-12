### Remote Animal Scan and Tensorflow GPU
1. Install Python3.7 `sudo apt-get install python3.7`, and upgrade pip `pip3 install --upgrade pip`
2. Clone RemoteAnimalScan `git clone https://github.com/hobbitsyfeet/RemoteAnimalScan.git`
3. Download and create a virtual environment `python3.7 -m pip install virtualenv ; python3.7 -m venv ./env37` then  `source ./env37/bin/activate`
4. Tensorflow-gpu requirement (for building grpcio) `sudo apt-get install python3.7-dev`
5. Install python packages `python -m pip install -r requirements.txt`

### Nvidia CUDA toolkit (10.0 for Ubuntu 18.04) and CuDNN 7.4
1. Check your version `nvcc --version`
2. [Install Nvidia CUDA toolkit 10.0](https://developer.nvidia.com/cuda-10.0-download-archive?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1804)
3. [Install CuDNN 7.4](https://developer.nvidia.com/cudnn-download-survey) 

Please note, this may change based on the system you have, please refer to the [tensorflow link below](https://www.tensorflow.org/install/source#gpu) for compatable versions.

### Compile sampling for the networks
1. Check what version CUDA_PATH has as default (should be 10.0) But if you have different versions, update this path.
1. Go to dependencies `cd ./dependencies` and compile the sampling by `bash tf_sampling_compile.sh`

_**NOTE:**_
If you see this error `cannot find -ltensorflow_framework`, [this link](https://github.com/bgshih/aster/issues/56) describes a solution by creating a symbolic link (an alias) to the real filename so tensorflow can be found.

This can be done by `cd RemoteAnimalScan/env37/lib/python3.7/site-packages/tensorflow/`
`sudo ln -s libtensorflow_framework.so.1 libtensorflow_framework.so`

Try `bash tf_sampling_compile.sh` again, some warnings may be shown but it should now compile just fine.

***

Useful links:

https://www.tensorflow.org/install/source#gpu

https://medium.com/@fmorenovr/installing-successfully-cuda-10-1-and-tensorflow-1-14-to-enable-gpu-processing-1b220dcb23b9
