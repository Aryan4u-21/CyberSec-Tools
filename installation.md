#Step 1 : Update & Upgrade the APT

sudo apt update 
sudo apt upgrade -y

#Step 2 : Install Snort dependencies

sudo apt install -y \ 
build-essential \ 
cmake \ 
pkg-config \ 
git \ 
autoconf \ 
automake \ 
libtool \ 
flex \ 
bison \ 
libpcap-dev \ 
libpcre2-dev \ 
libdumbnet-dev \ 
libhwloc-dev \ 
libluajit-5.1-dev \ 
libssl-dev \ 
zlib1g-dev \ 
liblzma-dev \ 
uuid-dev \ 
libunwind-dev \ 
ethtool

#Step 3. Create a working directory 

mkdir -p ~/snort-install 
cd ~/snort-install 

#Verify 

pwd

#Expected Output

/home/yourusername/snort-install 

#Download LibDAQ 

git clone https://github.com/snort3/libdaq.git 
cd libdaq 
./bootstrap
./configure 
make -j$(nproc) 
sudo make install 
sudo ldconfig
cd ~/snort-install 

#Step 5 : Download Snort 3

cd ~/snort-install 
git clone https://github.com/snort3/snort3.git 
cd snort3 

#Step 6. Configure Snort 

export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig:$PKG_CONFIG_PATH 
./configure_cmake.sh --prefix=/usr/local 

#Step 7. Compile Snort 

cd build 
make -j$(nproc) 

#Step 8. Install Snort 

sudo make install 
sudo ldconfig 

#Step 9. Verify Snort installation 

snort -V 

#Step 10. Locate the Snort configuration file 

find /usr/local -name snort.lua 
sudo snort -T -c /usr/local/etc/snort/snort.lua 

#Step 11. Identify your network interface 
ip -br addr 

#Step 12. Run Snort 

sudo snort -i ens33 -c /usr/local/etc/snort/snort.lua
