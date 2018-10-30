## Setup - mac/linux
* create an account on HCC
    * requires setting up Duo on your phone
### Access
* use Terminal to assess to the HCC supercomputers
```shell
ssh <username>@tusker.unl.edu
```
### File transfering
#### Use Terminal
* uploading from local to remote
```shell
scp -r ./<folder_name> <username>@tusker.unl.edu:/work/<group_name>/<username>
# it transfers a folder from the current directory (./) to the $WORK directory of the HCC supercomputer, Tusker.
``` 
* downloading from remote to local
$ scp -r <username>@tusker.unl.edu:/work/<group_name>/<username>/<folder_name> ./
# it transfers a folder from the $WORK directory of the HCC supercomputer, Tusker, to the current directory (./).
#### Use Cyberduck
## Setup - windows
* create an account on HCC
    * requires setting up Duo on your phone
### Access
* install Putty - a terminal emulator
    * use <tusker.unl.edu> as hostname
### File transfering
* install WinSCP - a program to transfer files between computers
    * use <tusker.unl.edu> as hostname

## Usefull Unix commands
* to fix the problem caused by transferring ASCII files using the binary or automatic option in WinSCP:
```shell
dos2unix <filename>
```