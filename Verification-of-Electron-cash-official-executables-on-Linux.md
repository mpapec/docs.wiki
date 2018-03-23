
### 1. Get all the files needed for verification

    https://electroncash.org/downloads/3.1.6/win-linux/ElectronCash-3.1.6.tar.gz
from [electroncash.org](https://electroncash.org/downloads/3.1.6/win-linux/ElectronCash-3.1.6.tar.gz), and 

    SHA256sum.ElectronCash-3.1.6.tar.gz.txt
    ElectronCash-3.1.6.tar.gz.sig
from [GitHub](https://github.com/fyookball/keys-n-hashes/tree/master/sigs-and-sums/3.1.6/win-linux)

###  2. Verify sha256 digest hash
On command line run a command,

    cat SHA256sum.ElectronCash-3.1.6.tar.gz.txt && openssl sha256 -r ElectronCash-3.1.6.tar.gz
which should confirm that both SHA256 hashes are identical,

    b5a1d28ef13e80ce221aa6d677f4ef8585f29c8f6f3b97fb07e13209782c5318  ElectronCash-3.1.6.tar.gz
    b5a1d28ef13e80ce221aa6d677f4ef8585f29c8f6f3b97fb07e13209782c5318 *ElectronCash-3.1.6.tar.gz

### 3. Verify author signature of executable file (optional step)

Install gnupg package,

    sudo apt-get install gnupg2

Download a public key and import it into gpg keychain,

    gpg2 --import <(curl -L https://raw.githubusercontent.com/fyookball/keys-n-hashes/master/pubkeys/jonaldkey2.txt)

which should give output like,

    gpg: key EFF1DDE1: public key "Jonald Fyookball <jonf@electroncash.org>" imported
    gpg: Total number processed: 1
    gpg:               imported: 1

and finally verify a signature,

    gpg2 --verify ElectronCash-3.1.6.tar.gz.sig
which should give a message with mandatory line `Good signature from "Jonald Fyookball <jonf@electroncash.org>"`

    gpg: assuming signed data in 'ElectronCash-3.1.6.tar.gz'
    gpg: Signature made Sat 17 Mar 2018 09:31:10 PM STD using DSA key ID EFF1DDE1
    gpg: Good signature from "Jonald Fyookball <jonf@electroncash.org>" [unknown]
    gpg: WARNING: This key is not certified with a trusted signature!
    gpg:          There is no indication that the signature belongs to the owner.
    Primary key fingerprint: D56C 110F 4555 F371 AEEF  CB25 4FD0 6489 EFF1 DDE1