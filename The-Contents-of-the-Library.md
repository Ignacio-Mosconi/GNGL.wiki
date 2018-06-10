## **The File Structure of _GNGL_**

Once you download the library, you will get a _zip_ file; uncompress it, and you will be presented with the _**"GNGL"**_ main folder. Inside it, the whole library is being held: all of the **headers** and _**lib**_ files. The former ones are found inside the **"include"** directory, whereas the latter ones are located inside the **"lib"** folder. _GNGL_ only has a **static** version of the library as of this moment, so there is no place for _**dll**_ files yet.

## **Naming Convention**

The _lib_ files are named in a fashion that makes it easy to find and recognize them. All of the modules are linked to a specific _lib_ file, and all of these files' names start with **"GNGL-"**. The next part consists of the **name of the module**, in lower case, and with each word separated using an underscore. The names are then appended with the version they belong to: **"-debug"** or **"-release"**. Lastly, there is an **"-s"** at the end that stands for **"static"**. In case a **dynamic** version of the library is added later on, then that version would end with **"-d"**.  Consequently, all of the library files will look like this:  
### _**GNGL-module_name-configuration-s**.lib_