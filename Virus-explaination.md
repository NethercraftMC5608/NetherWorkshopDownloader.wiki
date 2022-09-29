You've probably come here for "is this a virus?", i can assure you its not a virus.
## NetherWorkshopDownloader 2
[virus total link](https://www.virustotal.com/gui/file/595c1cc3e1f59d5d5b9032f6d83ce1def6fdc692335d930b3cc3a9ad39f6fed8?nocache=1)
__for lazys, heres a image.__
![image](https://user-images.githubusercontent.com/89841173/192072450-a86f264d-28aa-4cb0-b4f2-0813f296a122.png)

## NetherWorkshopDownloader 1
[virus total link](https://www.virustotal.com/gui/file/3b510d3a198b6706770079f83210207e64d6516d2cad581db101b22efc7272c6/detection)
__for lazys, heres a image.__
![image](https://user-images.githubusercontent.com/89841173/191187329-c8e37d52-fb4d-4785-9295-e407a8dd24f6.png)
As you can see, 4 out of 61 vendors flag NetherWorkshopDownloader2 as a virus. And 5 out of 61 vendors flag NetherWorkshopDownloader1 as a virus.

~~This is because this application executes a command to **allow** powershell scripts to run on your computer while running as an administrator and in a command prompt. Running a new application that is _malicious_ and able to exploit the enabled powershell can attack your computer.
**The script runs this following powershell command:**
`set-executionpolicy unrestricted`~~

**V1.1B does not use powershell and administrator privileges anymore!** [Download it now!](https://github.com/NethercraftMC5608/NetherWorkshopDownloader/releases/tag/V1.1B)
