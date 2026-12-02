# smartd

Disk health monitoring daemon from smartmontools.
It reads every disk's SMART data on a schedule, runs self-tests, and logs any change for the worse to the journal.
For the full explanation, see [Arch Wiki: S.M.A.R.T.](https://wiki.archlinux.org/title/S.M.A.R.T.)

## Quick setup

Monitor all disks, with a short self-test every day at 02:00 and a long one on the 1st of each month at 03:00:

```sh
sudo pacman -S smartmontools
sudo cp /etc/smartd.conf /etc/smartd.conf.bak
echo 'DEVICESCAN -a -n standby,q -W 4,45,55 -s (S/../.././02|L/../01/./03)' | sudo tee /etc/smartd.conf
sudo systemctl enable --now smartd
journalctl -u smartd -b --no-pager | grep Monitoring
```
