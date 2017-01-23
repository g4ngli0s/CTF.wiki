Una de hashes en formato password de la UAH:

    a522c8bf85a95c066bb2a8a85309c5c431652342
    1e230c2310c38677c2d1f9bf358539616f2fd89a
    c2b7df6201fdd3362399091f0a29550df3505b6a

Para los no alumnos de la UAH:
El formato de las contraseñas de la UAH es: 3 minúsculas, 1 carácter especial y 4 números.

Nota: el formato de la bandera es 'flag{}'

***

In this challenge, the following hashed passwords from the UAH are provided:

    a522c8bf85a95c066bb2a8a85309c5c431652342
    1e230c2310c38677c2d1f9bf358539616f2fd89a
    c2b7df6201fdd3362399091f0a29550df3505b6a

Hint: format of the passwords is: 3 lowercase, 1 special character, 4 numbers.

Note: flag format is flag{}

***

## (1) HASH IDENTIFICATION

First step is try to identify the hash type. We can use the 'hash-identifier' tool, included in Kali:

    $ hash-identifier
       #########################################################################
       #	 __  __ 		    __		 ______    _____	   #
       #	/\ \/\ \		   /\ \ 	/\__  _\  /\  _ `\	   #
       #	\ \ \_\ \     __      ____ \ \ \___	\/_/\ \/  \ \ \/\ \	   #
       #	 \ \  _  \  /'__`\   / ,__\ \ \  _ `\	   \ \ \   \ \ \ \ \	   #
       #	  \ \ \ \ \/\ \_\ \_/\__, `\ \ \ \ \ \	    \_\ \__ \ \ \_\ \	   #
       #	   \ \_\ \_\ \___ \_\/\____/  \ \_\ \_\     /\_____\ \ \____/	   #
       #	    \/_/\/_/\/__/\/_/\/___/    \/_/\/_/     \/_____/  \/___/  v1.1 #
       #								 By Zion3R #
       #							www.Blackploit.com #
       #						       Root@Blackploit.com #
       #########################################################################
    
       -------------------------------------------------------------------------
     HASH: 1e230c2310c38677c2d1f9bf358539616f2fd89a

    Possible Hashs:
    [+]  SHA-1
    [+]  MySQL5 - SHA-1(SHA-1($pass))

    Least Possible Hashs:
    [+]  Tiger-160
    [+]  Haval-160
    /....../

We get the same result for the 3 hashes.

## (2) BRUTEFORCE ATTACK TO THE SECOND HASH USING HASHCAT

We start a bruteforce attack against the second hash, using the 'hashcat' tool included in Kali and specifying 'SHA1' as hashing algorithm:

    # hashcat -m 100 -a3 hashes.txt ?l?l?l?s?d?d?d?d
    
    1e230c2310c38677c2d1f9bf358539616f2fd89a:uah#5674
    
    Input.Mode: Mask (?l?l?l?s?d?d?d?d) [8]
    Index.....: 0/1 (segment), 5800080000 (words), 0 (bytes)
    Recovered.: 1/3 hashes, 0/1 salts
    Speed/sec.: 14.51M plains, 14.51M words
    Progress..: 5800080000/5800080000 (100.00%)
    Running...: 00:00:06:40
    Estimated.: --:--:--:--
    
    Started: Sat Jan 21 01:13:54 2017            
    Stopped: Sat Jan 21 01:20:35 2017

Parameters used:

-m 100: SHA1 algorithm (see https://hashcat.net/wiki/doku.php?id=example_hashes)
-a3: bruteforce attack (a mask is specified, so it is a mask attack instead)
?l?l?l?s?d?d?d?d: mask (see https://hashcat.net/wiki/doku.php?id=mask_attack)
hashes.txt: file containing the hashes.

Results:

1e230c2310c38677c2d1f9bf358539616f2fd89a:uah#5674



