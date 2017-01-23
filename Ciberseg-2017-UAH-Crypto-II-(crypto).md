Una de hashes en formato password de la UAH:

    a522c8bf85a95c066bb2a8a85309c5c431652342
    1e230c2310c38677c2d1f9bf358539616f2fd89a
    c2b7df6201fdd3362399091f0a29550df3505b6a

Para los no alumnos de la UAH:
El formato de las contraseñas de la UAH es: 3 minúsculas, 1 carácter especial y 4 números.

***

In this challenge, the following hashed passwords from the UAH are provided:

    a522c8bf85a95c066bb2a8a85309c5c431652342
    1e230c2310c38677c2d1f9bf358539616f2fd89a
    c2b7df6201fdd3362399091f0a29550df3505b6a

Hint: format of the passwords is: 3 lowercase, 1 special character, 4 numbers.


***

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