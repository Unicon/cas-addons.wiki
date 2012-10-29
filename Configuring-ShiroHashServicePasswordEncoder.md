Since version 1.0.2 of cas-addons, there is an implementation of CAS' `PasswordEncoder` interface which exhibits stronger cryptography properties by offering the opportunity to configure `salt` for hashing, a number of `hashing iterations` as well as one of the following MessageDigest hashing algorithms:

* `MD2`	
* `MD5`	
* `SHA-1`
* `SHA-256`
* `SHA-384`
* `SHA-512`