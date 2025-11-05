# cisco-type14-crack
Cracking Cisco type 14 password hashes

Cisco $14$ passwords are a Cisco Type 5 (MD5) hash that has been auto-converted into a Cisco Type 9 (scrypt) format during a software upgrade.

Here is an example using password `Cisc0p@ssw0rd`

The line from the router config might look like this:

`username operator privilege 15 secret 9 $14$KmDD$y/9T.qH/iOgwwP$zgSYbRShXdtnHaZ0juN917H5.0rRPsxRiTtHae7Yrz.`

Parsing the hash:

```
$14$KmDD$y/9T.qH/iOgwwP$zgSYbRShXdtnHaZ0juN917H5.0rRPsxRiTtHae7Yrz.
    |    |              |
    |    |              ----- scrypt hash = zgSYbRShXdtnHaZ0juN917H5.0rRPsxRiTtHae7Yrz.
    |    ----- scrypt salt = y/9T.qH/iOgwwP
    ----- md5crypt salt = KmDD
```

Using your plaintext wordlist create a corresponding md5crypt wordlist using the md5crypt salt from the config.

```
PT wordlist:       command:                                      md5crypt.txt
...............................................................................................
cisco              openssl passwd -1 -salt KmDD 'cisco'          $1$KmDD$CGxDmAMJkcqfAPnULVW59/
Cisc0              openssl passwd -1 -salt KmDD 'Cisc0'          $1$KmDD$Nz7qYQ1AHRKHVLQfu0SQl/
P4$$w0rd           openssl passwd -1 -salt KmDD 'P4$$w0rd'       $1$KmDD$d5/4WLvO3/XWS8boI9loG.
Cisc0p@ssw0rd      openssl passwd -1 -salt KmDD 'Cisc0p@ssw0rd'  $1$KmDD$UjcRvKiOXVsm/dlMpKeMa.
```

Assemble a type 9 hash from the scrypt parts.

`$9$y/9T.qH/iOgwwP$zgSYbRShXdtnHaZ0juN917H5.0rRPsxRiTtHae7Yrz.`

Use hashcat mode 9300 with wordlist md5crypt.txt to try and crack the type 9 hash.<br />
If you are successful then map the md5crypt hash back to your plaintext source wordlist.<br />
In this example the successful password recovery would be this.<br />
```
hash      = $9$y/9T.qH/iOgwwP$zgSYbRShXdtnHaZ0juN917H5.0rRPsxRiTtHae7Yrz.
password  = $1$KmDD$UjcRvKiOXVsm/dlMpKeMa.
plaintext = Cisc0p@ssw0rd
```
