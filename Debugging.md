open virtualbox, start headless appliance

from terminal
`ssh -X -p 3022 openmdao@localhost`

cd to repos/Pycycle2/npsstestcases/

`python turbofan_wrap.py`

npss binary
`runnpss`



-------------
Shared Folder

right click application, settings -> shared folders -> auto-mount, make permanent

to softlink a shared folder
`ln -s /media/sf_MagnePlane ~/MagnePlane`