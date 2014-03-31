To Install the toolchain arm-gcc

Go to https://launchpad.net/gcc-arm-embedded/+download and download the 4.6-2012-q2 version. It may work with the newer ones too, but it is not tested.

<pre>
  sudo tar xvfj gcc-arm-none-eabi-4_6-2012q2-20120614.tar.bz2 -C /opt
  add the bin folder to your PATH by adding the following line to your .bashrc
  export PATH="$PATH:/opt/gcc-arm-none-eabi-4_6-2012q2/bin"
</pre>
