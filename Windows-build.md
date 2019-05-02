You can always run nPy through python `python nPy.py` either in windows or linux systems.
We also provide windows .exe binares, that can be made following the next steps under a linux system:

### Install wine, and Python under wine.
`sudo apt install wine`

`wine msiexec /i python-2.7.15.msi /L*v log.txt`

you may download latest Python 2.7 release [from python web site.](https://www.python.org/downloads/).

### Install PyInstaller on wine
`cd ~/.wine/drive_c/Python27`

`wine python.exe Scripts/pip.exe install pyinstaller`

### Install PyQt4 on wine
Get .whl from [here](https://www.lfd.uci.edu/~gohlke/pythonlibs/#pyqt4)
move it to: `~/.wine/drive_c/Python27`

`cd ~/.wine/drive_c/Python27`

`wine python.exe Scripts/pip.exe install PyQt4-4.11.4-cp27-cp27m-win32.whl`

### Build .exe
cd into nPy folder
`wine ~/.wine/drive_c/Python27/Scripts/pyinstaller.exe --onefile --noconsole -p "C:\Python27\Lib\site-packages\PyQt4" nPy.py`

### Check that it is working for Windows with wine
`wine ./dist/nPy.exe`
