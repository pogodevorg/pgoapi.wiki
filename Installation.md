## Installation (lib only - without pokecli etc.)

    pip.exe install  git+https://github.com/pogodevorg/pgoapi.git

## Alternative: setup.py installation
```sh
git clone https://github.com/pogodevorg/pgoapi.git
cd pgoapi
python setup.py install
```

## Windows-Users get xxhash lib here:  
http://www.lfd.uci.edu/~gohlke/pythonlibs/#xxhash  
choose the right one for your Python version and CPU architecture

# Windows installation instructions

Download Git for Windows [here](https://git-for-windows.github.io/) and install it.

Download Python 2 (latest 2.7.12) (32-bit: [here](https://www.python.org/ftp/python/2.7.12/python-2.7.12.msi), 64-bit: [here](https://www.python.org/ftp/python/2.7.12/python-2.7.12.amd64.msi)) and install it. When installing check that the python location gets appended to the PATH environment variable!

Then download [pip](https://bootstrap.pypa.io/get-pip.py) (right click that link and choose "Save Link As"), and double click the file you downloaded, assuming you installed Python correctly.

Download xxhash lib here:
http://www.lfd.uci.edu/~gohlke/pythonlibs/#xxhash  
choose the right one for your Python version and CPU architecture 
(32-bit download: [here](http://www.lfd.uci.edu/~gohlke/pythonlibs/zpcorkgj/xxhash-0.6.1-cp27-cp27m-win32.whl), 64-bit download: [here](http://www.lfd.uci.edu/~gohlke/pythonlibs/zpcorkgj/xxhash-0.6.1-cp27-cp27m-win_amd64.whl))

Open command prompt or Windows Powershell (recommended)
```sh
git clone https://github.com/pogodevorg/pgoapi.git
cd pgoapi
python setup.py install
```
If that fails, instead use ```pip.exe install  git+https://github.com/pogodevorg/pgoapi.git```

Get a hold of an encrypt.dll file or compile your own, and place in "Drive Letter":\Windows\System32

You can now test your setup by running ```./pokecli.py```