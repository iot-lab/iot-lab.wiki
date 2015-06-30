To Install the toolchain arm-gcc

Go to https://launchpad.net/gcc-arm-embedded/+download and download the 4_8-2014q1 version. It may work with the newer ones too, but it is not tested.

<pre>
  sudo tar -xzvf gcc-arm-none-eabi-4_8-2014q1-20140314-linux.tar.gz -C /opt
  # add the bin folder to your PATH by adding the following line to your .bashrc
  export PATH="$PATH:/opt/gcc-arm-none-eabi-4_8-2014q1/bin"
</pre>

For 64 bit system, 32 bit libc and libncurses are required to run the tools.
<pre>
  sudo apt-get install libc6:i386 libncurses5:i386
</pre>