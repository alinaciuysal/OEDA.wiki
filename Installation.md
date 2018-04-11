## Setting up and running locally

***
##### Tested with following configurations:
- Python **2.7.12**, R i386 **3.4.3** (32-bit), **Linux** 4.10.0-37-generic x86_64
- Python **2.7.12**, R i386 **3.4.3** (32-bit), **Windows** 10 Home (version 1709, build 16299.248)
        
##### 
- Download [CrowdNav](https://github.com/alinaciuysal/CrowdNav) & install required dependencies
    - [Resource to install setuptools](https://packaging.python.org/tutorials/installing-packages)
    - Resource to install SUMO for [Linux](http://sumo.dlr.de/wiki/Installing/Linux_Build) and [Windows](http://sumo.dlr.de/wiki/Installing/Windows_Build)
    - Run [Zookeeper & Kafka](https://kafka.apache.org/quickstart#quickstart_startserver)
    - Create a host entry by adding `127.0.0.1 Kafka` to `/etc/hosts` file

- Run [CrowdNav](https://github.com/alinaciuysal/CrowdNav) and start simulation

- Download [ElasticSearch 5.6.3](https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-5.6.3.tar.gz) and [follow these instructions](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-elasticsearch-on-ubuntu-16-04) according to ElasticSearch 5.6.3. Installation can be verified by sending a GET request to (or navigating via browser) `http://localhost:9200/`

- Download [R](https://www.r-project.org/). 
    - For **Linux** see [this tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-r-on-ubuntu-16-04-2).
    - For **Windows**: 
        * extend PATH variable with R's home. See [these instructions](https://cran.r-project.org/bin/windows/base/). [This](https://stackoverflow.com/questions/38712831/changing-path-in-environmental-variables-for-r-in-windows) and [this](https://stackoverflow.com/questions/24414540/rpy2-error-wac-a-mole-r-user-not-defined) might also be helpful.

- Download [OEDA](https://github.com/alinaciuysal/OEDA) 
- In `OEDA/R` folder:
    - Run `RScript install_packages.R`
    - Run `RScript start_R_server.R` (make sure `localhost:8004` is not being used before running)
- In `OEDA/Backend` folder:
    - Instructions to install libraries for **Windows**: (as they are around 80 MBs in total, we have not included them in the repository), [also see](https://stackoverflow.com/questions/38608698/error-with-pip-install-scikit-image/38618044#38618044) and [C++ compiler for Windows](https://www.microsoft.com/en-us/download/details.aspx?id=44266)
        - Install [pip](https://pip.pypa.io/en/stable/installing/) and run `pip install Tempita`
        - Download following wheels and install them by running `pip install wheel_name.whl`
            * [numpy‑1.13.3+mkl‑cp27‑cp27m](https://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy) Most libraries depend on this, so install this first.
            * [scipy‑1.0.0‑cp27‑cp27m](https://www.lfd.uci.edu/~gohlke/pythonlibs/#scipy)
            * [scikit_learn‑0.19.1‑cp27‑cp27m](https://www.lfd.uci.edu/~gohlke/pythonlibs/#scikit_learn)
            * [matplotlib‑2.2.0‑cp27‑cp27m](https://www.lfd.uci.edu/~gohlke/pythonlibs/#matplotlib)
            * [rpy2‑2.7.8‑cp27‑none](https://www.lfd.uci.edu/~gohlke/pythonlibs/#rpy2)
            * [pandas‑0.22.0‑cp27‑cp27m](https://www.lfd.uci.edu/~gohlke/pythonlibs/#pandas)
            * [Cython‑0.27.3‑cp27‑cp27m](https://www.lfd.uci.edu/~gohlke/pythonlibs/#cython)

    - Run `python setup.py install`
    - Change `user_db_config.json` according to your specifications (database host, port) by using `user_db_config.json.template` located in `/oeda/databases`
    - Change `experiment_db_config.json` if you would like to insert experiment data to an index instead of `rtx`
    - Run `npm install -g nodemon` 
    - Run `nodemon server.py`
    

- In `OEDA/Frontend` folder:
    - Run `npm install -g @angular/cli` 
    - Run `npm install`
    - Run `serve.sh` for Linux or `serve.bat` for Windows and navigate to `localhost:4200`

## Running via Docker

***
Under development