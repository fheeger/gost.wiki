# On Windows

1. Install PyQt5 into Blender
   * download **64bit** version of PyQt5 (from [here](http://sourceforge.net/projects/pyqt/files/PyQt5/PyQt-5.5.1/PyQt5-5.5.1-gpl-Py3.4-Qt5.5.1-x64.exe))
   * install into the python version bundled with blender, which is the folder called `python` inside your blender 
installation
2. Create a file called qt.conf inside your blender installation (in the same folder as your blender.exe) and put the following lines into this file (`D:/Program Files/Blender/2.73/python` is the path to you blender bundled python). Make sure to use forward (`/`) and not backward (`\`) slashes in the path


`[Paths]`  
`Prefix = "D:/Program Files/Blender/2.73/python/lib/site-packages/PyQt5"`  
`Binaries = "D:/Program Files/Blender/2.73/python/lib/site-packages/PyQt5"`

   