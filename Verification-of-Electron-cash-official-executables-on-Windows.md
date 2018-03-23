
### Get all the files needed for verification

    https://electroncash.org/downloads/3.1.6/win-linux/ElectronCash-3.1.6.exe
from [electroncash.org](https://electroncash.org/downloads/3.1.6/win-linux/ElectronCash-3.1.6.exe), and 

    SHA256sum.ElectronCash-3.1.6.exe.txt
    ElectronCash-3.1.6.exe.sig
from [GitHub](https://github.com/fyookball/keys-n-hashes/tree/master/sigs-and-sums/3.1.6/win-linux)

Optionally, you can install [gpg4win](https://www.gpg4win.org/) for verification of author digital signature.

###  Verify sha256 digest hash
On `cmd` line run a command,

    type SHA256sum.ElectronCash-3.1.6.exe.txt & certUtil -hashfile ElectronCash-3.1.6.exe sha256
should confirm that both SHA256 hashes are identical,

    f47cef242e9cbada02acd9d2487a12d3bf23b5ccbe2c7dbf3fcd082bad970a3f  ElectronCash-3.1.6.exe
    SHA256 hash of ElectronCash-3.1.6.exe:
    f47cef242e9cbada02acd9d2487a12d3bf23b5ccbe2c7dbf3fcd082bad970a3f
    CertUtil: -hashfile command completed successfully.

### Verify author signature of executable file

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
