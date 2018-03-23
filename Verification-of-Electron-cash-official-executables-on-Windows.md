
### 1. Get all the files needed for verification

    https://electroncash.org/downloads/3.1.6/win-linux/ElectronCash-3.1.6.exe
from [electroncash.org](https://electroncash.org/downloads/3.1.6/win-linux/ElectronCash-3.1.6.exe), and 

    SHA256sum.ElectronCash-3.1.6.exe.txt
    ElectronCash-3.1.6.exe.sig
from [GitHub](https://github.com/fyookball/keys-n-hashes/tree/master/sigs-and-sums/3.1.6/win-linux)

###  2. Verify sha256 digest hash
Download and install [7-zip](https://www.7-zip.org/download.html) software.

Right click on `ElectronCash-3.1.6.exe` and calculate sha256, which should be identical to that in `SHA256sum.ElectronCash-3.1.6.exe.txt` text file.

![](https://github.com/mpapec/docs/blob/master/sha256_1.png)

![](https://github.com/mpapec/docs/blob/master/sha256_2.png)


### 3. Verify author signature of executable file (optional step)

Download and install [gpg4win](https://www.gpg4win.org/) (gnupg for windows).

Download a public key from [GitHub](https://raw.githubusercontent.com/fyookball/keys-n-hashes/master/pubkeys/jonaldkey2.txt) and import it into gpg keychain,

    gpg --import jonaldkey2.txt
which should give output like,

    gpg: C:/Users/user/AppData/Roaming/gnupg/trustdb.gpg: trustdb created
    gpg: key 4FD06489EFF1DDE1: public key "Jonald Fyookball <jonf@electroncash.org>" imported

and finally verify a signature,

    gpg --verify ElectronCash-3.1.6.exe.sig
which should give a message with mandatory line `Good signature from "Jonald Fyookball <jonf@electroncash.org>"`

    gpg: assuming signed data in 'ElectronCash-3.1.6.exe'
    gpg: Signature made 03/17/18 21:30:44 W. Europe Standard Time
    gpg:                using DSA key 4FD06489EFF1DDE1
    gpg: Good signature from "Jonald Fyookball <jonf@electroncash.org>" [unknown]
    gpg: WARNING: This key is not certified with a trusted signature!
    gpg:          There is no indication that the signature belongs to the owner.
    Primary key fingerprint: D56C 110F 4555 F371 AEEF  CB25 4FD0 6489 EFF1 DDE1
