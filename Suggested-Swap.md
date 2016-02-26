Swap should be present to try and anticipate high load scenarios and prevent the server from crashing.

Suggest creating a swapfile of 10GB

```bash
dd if=/dev/zero of=/swapfile bs=1024 count=10485760
mkswap /swapfile
chmod -R 0600 /swapfile
swapon /swapfile
```

Then edit /etc/fstab and append the following line
```
/swapfile swap swap defaults 0 0
```

No need for reboot.
Verify swap by running free command