# Dctl Wiki

Welcome to the dctl wiki!

## Attention
- need root
- mkdir /data/daemon and touch /data/daemon/config first

### /data/daemon

```text
drwx------  3 root   root      3452 Nov 23 18:03 ./
drwxrwx--x 55 system system    4096 Nov 23 18:03 ../
-rw-------  1 root   root        58 Nov 23 03:23 config
...(Other files also permitted)
```

### /data/daemon/config

Each line represents a service, with the format: <service_name> <service_command>.

```text
service_1 /system/bin/sh /sdcard/xx.sh
service-2 stop logd
...(Others u like)
```

## Command

- dctl [start]
- dctl stop
- dctl status

- dctl start \<service\>
- dctl stop \<service\>
- dctl restart \<service\>
- dctl status \<service\>