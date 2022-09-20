You've probably come here for "is this a virus?", i can assure you its not a virus.

[virus total link](https://www.virustotal.com/gui/file/3b510d3a198b6706770079f83210207e64d6516d2cad581db101b22efc7272c6/detection)
__for lazys, heres a image.__
![image](https://user-images.githubusercontent.com/89841173/191187329-c8e37d52-fb4d-4785-9295-e407a8dd24f6.png)
As you can see, thats kinda low.

This is because this applications runs in administrator, in a command prompt, and runs a powershell script to **enable** powershell scripts to run on your computer.
This can be unsecure if running a different program that is _malicious_, and can take advantage of the enabled powershell and attack your computer.
**the script runs this following powershell command:**
`set-executionpolicy unrestricted`

**I have lost the source code for this project so i am unable to provide a open release but a compiled close release. Sorry! but most important stuff is still in the file.**