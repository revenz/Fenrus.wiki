## Docker
Connect a terminal into the docker container
Run the command 
```
./reset.sh
```
This will keep retain all your settings, but clear the system settings, to allow you to redo the initial configuration.

To redo the intiail configuration, just open Fenrus and you will be rediredcted to the initial configuration page.

From the initial configuration page, enter the Open ID Connect information for single sign on, or a administrator username/password for local users.

## Linux Install
Same as docker, just run 
```
./reset.sh
```
From the directory where you installed Fenrus.  You may have to make the reset.sh executable with

```
chmod +x reset.sh
```