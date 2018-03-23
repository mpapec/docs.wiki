
### 1. Get all the files needed for verification

    https://electroncash.org/downloads/3.1.6/mac/Electron-Cash-3.1.6-macosx.dmg
from [electroncash.org](https://electroncash.org/downloads/3.1.6/mac/Electron-Cash-3.1.6-macosx.dmg), and 

    Electron-Cash-3.1.6-macosx.dmg.sha256sum
    Electron-Cash-3.1.6-macosx.dmg.sig
from [GitHub](https://github.com/fyookball/keys-n-hashes/tree/master/sigs-and-sums/3.1.6/mac)

###  2. Verify sha256 digest hash
On command line run a command,

    cat Electron-Cash-3.1.6-macosx.dmg.sha256sum && openssl sha256 -r Electron-Cash-3.1.6-macosx.dmg
which should confirm that both SHA256 hashes are identical,

    8a6a6a813c2ea6f714d1e29b16f8775e150cd0ef1149f5f472683d684c1558fa *Electron-Cash-3.1.6-macosx.dmg
    8a6a6a813c2ea6f714d1e29b16f8775e150cd0ef1149f5f472683d684c1558fa *Electron-Cash-3.1.6-macosx.dmg

### 3. Verify author signature of executable file (optional step)

Download and install [gpgtools](https://gpgtools.org/) (gnupg for osx).

Download a public key and import it into gpg keychain,

    gpg2 --import <(curl -L 'http://ipv4.pool.sks-keyservers.net/pks/lookup?op=get&search=0x21810A542031C02C')
which should give output like,

    gpg: key 2031C02C: public key "Calin Culianu (NilacTheGrim) <calin.culianu@gmail.com>" imported
    gpg: Total number processed: 1
    gpg:               imported: 1
    gpg: no ultimately trusted keys found

and finally verify a signature,

    gpg2 --verify Electron-Cash-3.1.6-macosx.dmg.sig
which should give a message with mandatory line `Good signature from "Calin Culianu (NilacTheGrim) <calin.culianu@gmail.com>"`

    gpg: assuming signed data in 'Electron-Cash-3.1.6-macosx.dmg'
    gpg: Signature made Sat 17 Mar 2018 10:41:55 PM STD using DSA key ID 2031C02C
    gpg: Good signature from "Calin Culianu (NilacTheGrim) <calin.culianu@gmail.com>" [unknown]
    gpg: WARNING: This key is not certified with a trusted signature!
    gpg:          There is no indication that the signature belongs to the owner.
    Primary key fingerprint: D465 135F 97D0 047E 18E9  9DC3 2181 0A54 2031 C02C
