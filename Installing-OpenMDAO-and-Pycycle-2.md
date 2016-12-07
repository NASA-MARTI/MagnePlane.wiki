# On OSX

## To install OpenMDAO
1) download anaconda3 [here](http://repo.continuum.io/archive/Anaconda3-4.0.0-MacOSX-x86_64.sh)

2) in a terminal, from the directory where anaconda3 was downloaded, type `bash Anaconda3-4.0.0-MacOSX-x86_64.sh`

3) choose install directory (I left the default) 

4) in a terminal type `source ~/.bash_profile` then restart the terminal 

5) in a terminal type `conda create -n openmdao3 python=3.5`  

6) in a terminal type `source activate openmdao3` (repeat this step every time to activate this sandbox, or write a script to do it for you)

7) in the activated (openmdao3) terminal `conda install numpy scipy matplotlib` 

8 ) in the activated (openmdao3) terminal, navigate to the cloned OpenMDAO folder (`git clone https://github.com/OpenMDAO/OpenMDAO`) and run `pip install -e .` (edited)
and you should be good to go! to run python 2, no need to do anything, to run python3, `source activate openmdao3`

## To install Pycycle2

1) from a terminal `git clone https://github.com/OpenMDAO/Pycycle2.git`

2) navigate into the cloned folder and run, `python setup.py develop`