
### Get all the files needed for verification

    https://electroncash.org/downloads/3.1.6/win-linux/ElectronCash-3.1.6.exe
from [electroncash.org](https://electroncash.org/downloads/3.1.6/win-linux/ElectronCash-3.1.6.exe)

    SHA256sum.ElectronCash-3.1.6.exe.txt and ElectronCash-3.1.6.exe.sig
from [GitHub](https://github.com/fyookball/keys-n-hashes/tree/master/sigs-and-sums/3.1.6/win-linux)

Optionally, you can install [gpg4win](https://www.gpg4win.org/) for verification of author digital signature.

###  Verify sha256 digest hash

    type SHA256sum.ElectronCash-3.1.6.exe.txt & certUtil -hashfile ElectronCash-3.1.6.exe sha256
should confirm that both SHA256 hashes are identical,

    f47cef242e9cbada02acd9d2487a12d3bf23b5ccbe2c7dbf3fcd082bad970a3f  ElectronCash-3.1.6.exe
    SHA256 hash of ElectronCash-3.1.6.exe:
    f47cef242e9cbada02acd9d2487a12d3bf23b5ccbe2c7dbf3fcd082bad970a3f
    CertUtil: -hashfile command completed successfully.