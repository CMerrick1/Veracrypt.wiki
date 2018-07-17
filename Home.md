Using Veracrypt

1: Download the current version of Veracrypt from the Veracrypt website: https://www.veracrypt.fr/en/Downloads.html

2: Verify the files were downloaded, then use **tar -xvf veracrypt-1. ==Current_Version== -setup.tar.bz2**

3: Run the set up you wish to use. For a GUI tutorial: 
https://www.veracrypt.fr/en/Beginner%27s%20Tutorial.html

![](file:///C:\Users\cmerr\Documents\veracrypt tutorial/vera1.png)


4: Follow the brief set up process for Veracrypt

![](file:///C:\Users\cmerr\Documents\veracrypt tutorial/vera2.png)

![](file:///C:\Users\cmerr\Documents\veracrypt tutorial/vera3.png)

5: Now that Veracrypt is installed, it can be run anywhere to create encrypted file containers. To begin, use the touch command to create a file that will be converted to an encrypted file container. For example, bar.txt will become an encrypted file container, located on the path /home/cmerrick/foo/bar.txt

6: To begin, use **veracrypt -t -c** . It will ask several questions about what type of container you want to use, what form of encryption, what file system to use. Make sure to put the entire path to the container you wish to create. It will then prompt you to enter a passphrase twice, longer the passphrase the more secure the container.

![](file:///C:\Users\cmerr\Documents\veracrypt tutorial/vera4.png)

![](file:///C:\Users\cmerr\Documents\veracrypt tutorial/vera5.png)

![](file:///C:\Users\cmerr\Documents\veracrypt tutorial/vera6.png)

7: After creating the container, in order to access it, you must first mount it. To do this use **veracrypt /path/to/container /path/to/mount/point**. You can mount the container anywhere, it does not need to be at the original location it was made at. To unmount containers simply use **veracrypt -d**
Note: Containers will automatically unmount at shutdown but will remain mounted if the user only logs off.

![](file:///C:\Users\cmerr\Documents\veracrypt tutorial/vera7.png)

![](file:///C:\Users\cmerr\Documents\veracrypt tutorial/vera8.png)

8: For any questions, consult **veracrypt --help** 

![](file:///C:\Users\cmerr\Documents\veracrypt tutorial/vera9.png)