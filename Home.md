Josh from netfilterqueue e-mailed me and said they fixed Netfilterqueue for py3.9 and it will be on " pypi shortly ".
That being said, deprecates this wiki, but find it useful to add another version of python (3.6) or maybe (3.4) altinstall 
alongside py3.9(2.7)
Welcome to the netfilterqueue wiki! netfilterqueue, for now, does not work with py3.7,3.8, 3.9, but it works with py3.6

I noticed a lot of persons having difficulty with netfilterqueue. A good place to do some research is:

1. https://github.com/kti/python-netfilterqueue

2. https://stackoverflow.com/search?q=netfilterqueue&s=cb3e5aa4-bcdc-42a2-af2a-4396d0f39d90

installing it = https://github.com/kti/python-netfilterqueue :                       
Debian or Ubuntu:

apt-get install build-essential python-dev libnetfilter-queue-dev

git clone https://github.com/kti/python-netfilterqueue.git

cd python-netfilterqueue

python setup.py install

The thing I wanted to talk about was kali 2021 and persons with py 2.7 and py3.9 on their system. Security and sha ckecksum are on you. I am not your security enforcer here, so be warned.
so you can download the compressed tar file of python3.6.13 to your Desktop unzip it there.
So: 

kali$ cd Desktop

kali/Desktop$ cd Python-3.6.13

kali/Desktop/Python3.6.13$ ls

look for the configure

kali/Desktop/Python3.6.13$ sudo ./configure --enable-optimizations

let it run type y for yes

$ sudo make altinstall

Don't make install. It will mess most everyone up.
Now you should have three versions of python installed side by side assuming you started with py2.7 and py3.9
or whatever two versions you may or may not have had to start with.
Check versions:
kali/Desktop/Python3.6.13$ cd

kali$ python

kali$ quit()

kali$ python3
 
kali$ quit()

kali$ python3.6

kali$ quit()

$ python3.9

$ quit()

I hope some of the information here helps with your research and problems if any?

