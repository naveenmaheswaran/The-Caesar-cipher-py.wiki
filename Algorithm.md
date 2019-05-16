The Caesar cipher is a type of substitution encryption. It is considered one of the easiest algorithms to implement. It was used by and is named after Julius Caesar. This cipher is however easily broken through different techniques such as frequency analysis.

Substitution encryption is a type of encryption where some letter is replaced by another letter some constant number away.

For instance, below I have an encrypted message using Caesar cipher and a right rotation of twenty three places, or equivalently a left shift of 3 (the “shift”/ “rotation” parameter is called the “key”):

EBIIL COFBKA

Once encrypted, the message becomes slightly unreadable. But, equipped with the secret pass code or “key” I text the sender, s/he can decrypt it and get the original message:key = 3

HELLO FRIEND
![algo](https://cdn-images-1.medium.com/max/800/1*XYYKQ4IeyTjn5YsAj8eTig.png)
So the key was a left shift of 3 or equivalently a right shift of 23. You can see what that looks like for the alphabet below for the matching characters.

Plain Text:    ABCDEFGHIJKLMNOPQRSTUVWXYZ
Cipher Text:   XYZABCDEFGHIJKLMNOPQRSTUVW

Formula:
![formula](https://cdn-images-1.medium.com/max/800/1*DZVOUL45cTL2LAvoY4oRxA.png)

![formula decrypt](https://cdn-images-1.medium.com/max/800/1*uQEoPVpBU8rzGg5lwrBo4A.png)