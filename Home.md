**CAESAR_CIPHER**:
         It is a type of substitution cipher where each letter in the original message (which in cryptography is called the plain text) is replaced with a letter corresponding to a certain number of letters shifted up or down in the alphabet.I have developed this app for securing the data and hiding the information.

**Encryption**
        Caesar cipher encryption algorithm is one of the most simplest and widely used encryption algorithms. In this algorithm every alphabetical character in the plain text is replaced by a character/letter some fixed number of positions down the alphabet. 
                                     E(x)=( x + n ) mod 26 
For an example consider the following plain text. 
Plain Text: A B C D E F 
Key: 3 
Cipher Text: D E F G H I 
         Every letter of the plain text have been incremented by the provided key value. The same procedure is carried out in decryption but the difference is the value of the key is decreased from the cipher text in order to get the respective plain text.

**Decryption**
       Decryption of the encrypted text (called the cipher text) would be carried out similarly, subtracting the shift amount. 
                                   D(x)=( x - n ) mod 26 
For an example consider the following cipher text. 
Cipher Text: D E F G H I 
Key: 3 
Plain Text: A B C D E F 
First used by Julius Caesar, the Caesar Cipher is one of the more well-known older historical encryption and decryption methods.