# Settings  

  
***
  
```verbose = False```:  
enable/disable logging all output to the terminal  
> (noisy when on; writing to log file recommended)  

  
***
  
```logging = True```:  
enable/disable logging;  
> may provide boost in performance  
> only use if you are sure everything works fine on your system first  

  
***
  
```logfile_overwrite = True```:  
enable/disable log overwrite  
> useful for tracking changes or troubleshooting load order overwrites  

  
***
  
```logfile_main = './vfs_main.log'```:  
sets main logfile path  
> change this if you want to log processing events to a different file  

  
***
  
```logfile_in = './vfs_in.log'```:  
sets loading logfile path  
> change this if you want to log intake events to a different file (used for `./onLoad.py`)  


  
***
  
```logfile_out = './vfs_out.log'```:  
sets unloading logfile path  
> change this if you want to log outtake events to a different file (used for `./onUnload.py`)  

  
***
  
```workDir = os.getcwd()```:  
sets base working directory  
> change this if you want the game to always run in a specific directory  

  
***
  
```baseGameDir = './SSE.backup/'```:  
sets base game directory  
> change this to your base game backup directory  
> probably should be a backup of the base game in a working version  
  
***
  
```modsDir = './SSE.mods/'```:  
sets mods parent directory  
> change this to your mods directory  
> currently supported convention is to unpack each mod separately into it's own directory, with the file structure mirroring the contents of the root game directory 1:1  
> ```'./SSE.mods/00-skse/skse64_loader.exe'```  
> ```'./SSE.mods/01-ussep/data/ussep.esp'```  
> ```'^-this-is-^'``` where to point specifically, fully inclusive, on your system  
> -p.s. (the trailing slash matters)  

  
***
  
```vfsDir = './vfs'```:  
sets virtual file system directory  
> change this if you want to save the virtual file system to a different folder  
> this is the folder that the game should be run from  
> relative uplinks are buggy (i.e. do not use `./../TESV`, whereas `./TESV` should work fine as long as you load from the same place every time)  

  
***
  
```manifestPath = './mfs'```:  
sets base directory for hash mirror
  
```manifestPathPrior = f"{manifestPath}/prior"```:  
sets directory for hash mirror during loading
  
```manifestPathPost = f"{manifestPath}/post"```:  
sets directory for hash mirror during unloading

  
```manifestPathJson = './manifest.json'```:  
sets path for hash mirror manifest output file  

  

> change these if you want the game to save manifest data to a different directory  
#-p.s. (the lack of trailing slash matters)  

  
***
  
```overwriteDir = #f"{modsDir}99-overwrite"```:  
sets overwrite directory  
> change this to your overwrite directory in your mods directory  
> for instance, if you are numbering your mod directories for load order purposes from 0-99, a value of "./<mods directory>/99-overwrite" will load last;  
> a separate folder such as `./<mods directory>/98-cold_overwrite` is recommended for `.ini` and other files you want to load last but never accidentally replace  
> currently supported convention is to unpack each mod separately into it's own directory, with the file structure mirroring the contents of the root game directory 1:1;  
  
> as an example for skyrim:  
```
   $ ls ./SSE.mods/
   00-executable_patch/
   01-skse/
   02-ussep/
   03-skyui/
   ...

   $ ls ./SSE.mods/01-skse/
   data/
   src/
   skse64_x_x_xxx.dll
   skse64_loader.exe
   ...
```  

  
***
  
```timidCopy = False```:  
sets failout flag for startup procedure during `./onLoad.py`  
> disable this if you don't care about the vfs already existing on disk when loading  
> **this option may have strange and unintended consequences, such as rogue files in the overwrite**  

  
***
  
```removeDuringUnload = False```:  
sets directory removal flag for teardown procedure during `./onUnload.py`  
> enable this if you want to automatically delete the vfs and manifest after the unload script completes  
> note that the load script will fail if an existing vfs dir exists, to prevent data loss  
> enabling this flag should not lose files, as changes are written to the overwrite_directory  

  
***
  
```blacklist = {}```:  
comma-seperated, quote enclosed set of file-paths to exclude during file events

  
***
  
```troubleChars = {' ','&',"'",'"','$','(',')','`'}```:  
comma-seperated, quote enclosed set of characters to escape during certain command chains  
> add entries to prevent certain characters from being loaded  
> use if you run into `file not found` errors on manifest dump  

  
***
  
```threadcount=8```:  
sets threadcount during used batch processing  
> change to increase/decrease threadcount during copying/hashing/dumping  
> 'safe' value is your cpu core count ("nicest" performance)  
> 'overclock' value is 3x your cpu core count ("fastest" performance; will grind ur cpu)  
> (recommended values between 1-256 depending on system.  
> set it to your core count if you do not know what to set it to  
>  
>  values higher than 8 are not recommended unless you  
>  are certain the load your processer can handle is not  
>  exceeded.  
>  
>  ctds, and segfaults lurk- beware.)  

  
***
  
```maxHashFails = 1```:  
sets amount of retries on hashing before doubling the timeout period below  

  
***
  
```hashFailsTimeout = 1```:  
sets timeout period between hashing failures  

  
***
  
```fastHashing = True```:  
sets flag for enabling faster hashing procedure  
> enabling this sets the file hashing to only compare file meta data rather than bitwise content  
> current implementation seems potentially borked when `removeDuringUnload` and/or `timidCopy` are `False`  
> **use at own risk, always check `{modsDir}99-overwrite` after unloading if you want to be safe**  

  
***
  
