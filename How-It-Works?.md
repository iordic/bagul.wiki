## 1. JPEG file format in hexadecimal
Based on this info about JPEG from [Corkami](https://github.com/corkami/pics):
![JPEG binary](https://raw.githubusercontent.com/corkami/pics/master/binary/JPG.png)
## 2. Bagul hexadecimal appending data
I've decided to try appending fake data at the end of the file and test if it works.<br>
And it's working! The modified file looks like this at its end (in hexadecimal values):<br><br>
![Fake EOF](https://user-images.githubusercontent.com/18122773/31580010-09f0cf20-b144-11e7-9113-666d0e3371bf.png)
<br><br>So, we can say that the **maximum length** in characters (bytes) of the hidden message is the maximum value of a positive _**int**_ max value.
* The mark "bagul" is inserted for later identification of message.
* Fake EOF is inserted for error preventing. And original EOF is conserved because if it's removed we deforme the image.
## 3. Flowchart of algorithm
![flowchart](https://user-images.githubusercontent.com/18122773/31577732-4d543f3e-b114-11e7-8344-4b164f00b9b8.png)