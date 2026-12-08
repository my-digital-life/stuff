
```bash
sudo apt clean
sudo journalctl --vacuum-time=7d
```

```
df -h /
```

```bash
sudo dd if=/dev/zero of=/zerofile bs=1M status=progress || true
sync
sudo rm -f /zerofile
sync
```


```bash
sudo fallocate -l $(df --output=avail / | tail -1)K /zerofile
sync
sudo rm -f /zerofile
sync
```

