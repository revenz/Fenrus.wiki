If for some reason you need to reset your configuration, or switch authentication strategies (e.g. switching to OpenID Connect), you can run reset.sh

This will delete the "System Settings" but leave all users, system search engines, system groups.  

## Docker
Connect a terminal to the docker container, then run
```
reset.sh
```

## Linux
Navigate to the Fenrus directory
Make the reset.sh file executable
```
chmod +x reset.sh
```
Run the reset script
```
reset.sh
``` 