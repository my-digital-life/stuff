# stuff

ubuntu26@ubuntu26:~$ df -h /
Filesystem                         Size  Used Avail Use% Mounted on
/dev/mapper/ubuntu--vg-ubuntu--lv   58G  5.8G   50G  11% /
ubuntu26@ubuntu26:~$ 

```bash
sudo dd if=/dev/zero of=/zerofile bs=1M status=progress || true
sync
sudo rm -f /zerofile
sync
```

```text
53378809856 bytes (53 GB, 50 GiB) copied, 17.0083 s, 3.1 GB/sdd: IO error: No space left on device
```

```bash
df -h /
```
```text
Filesystem                         Size  Used Avail Use% Mounted on
/dev/mapper/ubuntu--vg-ubuntu--lv   58G  5.8G   50G  11% /
```

```
ubuntu26@ubuntu26:~$ df -h /
Filesystem                         Size  Used Avail Use% Mounted on
/dev/mapper/ubuntu--vg-ubuntu--lv   58G  5.8G   50G  11% /
ubuntu26@ubuntu26:~$ 
```
