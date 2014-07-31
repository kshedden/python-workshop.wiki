Installing Python and the libraries used in this workshop from scratch is possible, but challenging and time consuming.  The easiest way to get up and running quickly with Python is to either use a cloud service, or to install a single integrated Python distribution.  Here are some Python distributions that are suitable for data analytic work:

* Enthought Canopy (https://www.enthought.com/products/canopy)

* Continuum Anaconda (http://continuum.io/downloads)

* Python-xy (https://code.google.com/p/pythonxy/) -- Windows only

### Installing Python from source

If you use Linux or Mac, you can install core Python by downloading the source tarball (pythonxxx.tar.gz), and following these steps (change pythonxxx to the specific file name):

gunzip pythonxxx.tar.gz
tar -xvf pythonxxx.tar
cd pythonxxx
./configure
make
make install

Note that you need to have root access to do this.  If you do not have root access, it is possible to install everything in an arbitrary location by using "./configure --prefix=/path/to/location".

 
* Install core Python, libraries, and tools from source

  * gunzip, tar -xvf, ./configure, make, install

    python setup.py build

* Install binaries one-by-one

  * Using a package manager:

       Ubuntu?

    * Find and run the exe files for Windows

