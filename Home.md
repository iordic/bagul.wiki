### **What is Bagul?** 
Bagul is simply a java program that hides an encrypted message into _JPEG_ files. The messages are inserted in the JPEG files with **AES-256** encryption.
<br>The key for the encryption is the **SHA-256** hash of the password and the SALT used is its **MD5** hash (_not very secure_).
>Warning: Do not pass images across applications where these will be compressed, or message will be erased. (e.g. Whatsapp, Twitter...)