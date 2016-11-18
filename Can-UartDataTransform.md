# These codes made for packet analysis and packaging the compute result.
# unpackage.py
this script input the text file. And then, it would output files in \result\x_x_out.
## How to use it
call the unpackage.bat file. This file will delete the .\result\, and then, it would call the unpackage.py. In this step, we need input a text. At the end of this, the result would be in .\result\.
# process.m
this script input the trance data from the result whitch come from unpackage.py. And then, it will output the coefficients of the model in \result\x_x_result.
# package.py
thsi script input the coefficients of the model and send the bytes by the serial or save the bytes in a file.
## How to use it
call the package.bat file, This file will call the package.py. Before this, we need give the serial's ID and the TOF's ID.