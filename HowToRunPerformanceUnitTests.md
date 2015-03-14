# How to run performance unit tests #

  1. `svn co https://putty-aes-ni.googlecode.com/svn/trunk .`
  1. or have local copy without **.exe и**.txt
  1. `cd aestest`
  1. `./run.sh -p`
  1. Be sure that CPU supports AES-NI (Checking for AES-NI support... found)
  1. Wait...
  1. There are 2 new files, perf-original.txt and perf-output.txt. First one is for standard version, second is for AES-NI version.

# Comments #

  1. Format of output files is following: |code|keylen|blocklen|time|
|:---|:-----|:-------|:---|
  1. Codes: |0 - encryption|1 - decryption|2 - sdctr|


## Defaults ##
  1. Every experiment is made 30 times
  1. Range of memory is from 16 bytes to 256 Mbytes
  1. SDCTR tests are disabled
  1. Optimization of both AES algorithms is enabled, to turn it off, change $(OPT) to $(NOOPT) in Makefile.