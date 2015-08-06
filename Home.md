Welcome to the MATLink wiki!

First obtain the files

    cd ~/uavbook
    git clone https://github.com/MAGICC-UAVbook/MATLink.git

Make sure you have matlab installed
Matlab in linux requires gcc/g++ 4.7 compilers but usually 4.8 is already installed
Get the 4.7 compiler and set it as the default.

    sudo apt-get install gcc-4.7 g++-4.7
    sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.7 40 --slave /usr/bin/g++ g++ /usr/bin/g++-4.7 
    sudo update-alternatives --config gcc

Next you need to tell the compiler where the matlab libraries are.

    cd ~/
    echo "export MATLAB_ROOT=/usr/local/MATLAB/R2015a" >> .bashrc
    echo "export CXXFLAGES=\"\$CXXFLAGS -fPIC\"" >> .bashrc
    source .bashrc

Use qtcreator to open the project

    cd ~/uavbook/MATLink
    atcreator CMakeList.txt
