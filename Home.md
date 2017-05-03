1. module configurations

 login in to comet and add those the following lines in the .bashrc file. 
 ```shell
module unload intel                                                                                                                                                                                                                           
module load gnutools
module load gnu openmpi_ib
echo `module list`
 ```

 Logout and login again to see whether the correct module is listed or not, you should get the following information for the next login:
 ```
Unloading compiler-dependent module mvapich2_ib/2.1
Currently Loaded Modulefiles:
  1) gnutools/2.69      2) gnu/4.9.2          3) openmpi_ib/1.8.4
 ```
2. prepare dataspaces

 extract the package
 ```shell
tar -xzvf dataspaces-latest.tar.gz 
 ```

 configure
 ```shell
cd dataspaces-1.6.1/
./autogen.sh
 ```

 **specify the directory you want Dspaces to be installed**
 ```shell
./configure --prefix=/your/path/to/ds-install --enable-dimes --with-ib-interface=ib0 
CC=mpicc CXX=mpicxx FC=mpif90 CFLAGS="-fPIC -lpthread -lm" &> config.lifen.log
make
make install
 ```

3. skeleton package
 ```
tar -xzvf feng_skel.tar.gz
cd feng_skel/
 ```
 in the Makefile, **specify the dataspaces installation directory**
 ```shell
DATASPACES_ROOT=/your/path/to/ds-install
 ```
then build the skeleton applcation
 ```
make
 ```
 copy dspaces server binary to current directory
```
 cp /your/path/to/ds-install/bin/dataspaces_server ./
```
 then run the scripts provided by rutgers
 ```
sbatch rutgers.job
 ```
