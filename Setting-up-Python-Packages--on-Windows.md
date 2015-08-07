In order to run the manual upload on a Windows platform, some steps have to be taken to set up the correct modules. 

First, python must be installed. [Download](https://www.python.org/downloads/) version 2.7.10 (version 3.x works, but 2.x is easier). Navigate to the "Downloads" folder and double click the installer which you just downloaded to start the installer.

Once the installation process is finished, go to the Start menu, right click "Computer", and go to "Properties". Click "Advanced system settings" and under the "Advanced tab", go to "Environment Variables". In the "System variables" list, select "Path" and click "Edit". In the Variable value field, append ";C:\Python27" to the end of the text. Exit with the "OK" button.

Download these packages and put them in a folder of your choosing (I made a new folder, "C:\pythonMods"):
* [C++ Compiler](http://www.microsoft.com/en-us/download/confirmation.aspx?id=44266)
* [cython](https://github.com/cython/cython/archive/master.zip)
* [lxml](https://pypi.python.org/packages/2.7/l/lxml/lxml-3.4.4.win32-py2.7.exe#md5=f69924a6a43d992bf91daf8b0cb25db2)
* [xlrd](https://github.com/python-excel/xlrd/archive/master.zip)
* [requests](https://github.com/kennethreitz/requests/archive/master.zip)
* [dateutil](https://github.com/dateutil/dateutil/archive/master.zip)
* [bitstring](https://pypi.python.org/packages/source/b/bitstring/bitstring-3.1.3.zip)
* [suds](https://github.com/unomena/suds/archive/master.zip)

First navigate to the folder with these packages and double click the package "VCForPython27.msi". This will start the Windows installer for the C++ compiler used by some of the packages. The installation process should be straightforward.

Navigate back to the folder with the downloaded packages and unzip each of the .zip folders (right click, select "Extract Here" for each). Then go to the Start menu and type "cmd" into the search box. Click on the "cmd.exe" result of the search to open a command line.

To navigate in the command line, type the command "cd" (change directory) and the path to the destination. A good way to get that path is to navigate to the folder in Windows Explorer and copy the path from the top navigator field in the window. For example, to navigate to the folder pythonMods and install cython, I would type these commands:

    cd C:\pythonMods
    cd cython-master
    python setup.py install
    cd ..

This navigates to the parent folder pythonMods, then down to the specific package folder, executes the installation, and then navigates to the parent folder (".." in the command line refers to the parent folder of wherever you currently are).
Repeat this process for each of the packages that downloaded in a .zip file. Notice that lxml will have an installer package and can be installed like "VCForPython27". Also, the order of the packages is important, as some of them require others in order to work. Follow the order I've listed them in and you should be fine.

When you've finished adding all of the packages, test the upload scripts. I've included a sample xls file named "5G0E3559-sample.xls" for manual upload, so this command should allow you to perform a test:

    python data_transfer.py -xls 5G0E3559-sample.xls -nu -v

With the -nu option, no data will be uploaded, so the test can be run safely without putting duplicates in the database.