# Checkout #

  1. `svn co https://putty-aes-ni.googlecode.com/svn/trunk .`
  1. or have local copy without **.exe и**.txt
  1. `cd aestest`

# Make #

You are able to build 4 binaries:

| | SW AES | AES NI |
|:|:-------|:-------|
| Encrypt | bin/sshaes-demo | bin/sshaesni-demo |
| Decrypt | bin/sshaes-demo-decode | bin/sshaesni-demo-decode |

# Run #

Syntax is the same as 'cp' command:
`<sshdemo> src dst`

# Known issues #
  * If file size is not multiple of 16 bytes, last bytes may be encrypt/decrypt incorrect.