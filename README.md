# Turning an Old Laptop into a NAS with Debian 12 & OpenMediaVault

I repurposed my old Lenovo G500s laptop (Intel i3) into a home NAS using **Debian 12** and **OpenMediaVault (OMV)**. This guide documents the working steps and the key pitfalls to avoid, so you don’t waste time repeating my mistakes.


## 1. Install Debian 12 (No Desktop)

* Download Debian 12 netinst ISO ([Link](https://cdimage.debian.org/cdimage/archive/12.0.0/amd64/iso-cd/)).
* During installation, **do not select a desktop environment** (GNOME, XFCE, etc.).
  OMV does not support installation on systems with a desktop environment.
* Install only the following and uncheck everything else:

  * `SSH server`
  * `standard system utilities`
* Use guided partitioning unless you plan custom layouts. I kept a root partition and swap only.


## 2. Network Setup

* Initially, I used Wi-Fi, but moved to Ethernet for stability.
* To avoid DHCP fallback (`169.254.x.x`), configure Ethernet with DHCP:

  ```bash
  sudo nano /etc/network/interfaces.d/eth0
  ```

  ```ini
  auto eth0
  iface eth0 inet dhcp
  ```
* Restart networking:

  ```bash
  sudo systemctl restart networking
  ```
* Verify with:

  ```bash
  ip a
  ping 8.8.8.8
  ```


## 3. Install OpenMediaVault (OMV)

Run the official OMV install script:

```bash
wget -O - https://github.com/OpenMediaVault-Plugin-Developers/installScript/raw/master/install | sudo bash
```

⚠️ Notes:

* Only works on **Debian minimal (no desktop)**.
* If you installed a desktop, strip it or reinstall Debian Lite.

Once finished, OMV WebUI is available at:

```
http://<your-server-ip>
```

Login:

* **User:** `admin`
* **Password:** `openmediavault`

---

## 4. Mount and Share Storage

I reused an old HDD with multiple NTFS partitions. Steps:

1. **Mount Disks**

   * In OMV WebUI: *Storage → Disks* → select disk → *Wipe* (if new) or *Mount* (if existing).
   * NTFS partitions mounted fine without wiping.

2. **Create File Systems / Shared Folders**

   * *Storage → File Systems* → select partitions → *Mount*.
   * *Storage → Shared Folders* → create shared folder for each partition or directory.

3. **Export over NFS (for Linux/Mac clients)**

   * *Services → NFS → Shares → Add*
   * Select shared folder, set `rw` permissions, apply.

   This creates exports like:

   ```
   /export/Container5 192.168.1.0/24(rw,insecure,subtree_check)
   ```


## 6. Access from macOS/Linux

On the client (Mac in my case):

```bash
sudo mkdir -p /Volumes/Container5
sudo mount -t nfs 192.168.1.110:/export/Container5 /Volumes/Container5
```

Now I can browse the partition contents from Finder or terminal.


## 7. Key Lessons

* Don’t install Debian 12 with a desktop environment → OMV installer will fail.
* If SSH stops working with *“user not allowed”*, check `/etc/ssh/sshd_config` and `AllowGroups`.
* Ethernet is more reliable than Wi-Fi for a NAS.
* OMV exports NFS shares under `/export/<name>`, not directly from `/srv/...`.
* Always mount partitions in *OMV WebUI → File Systems* before creating shared folders.
* NTFS works, but ext4 is better for Linux-native disks.


## Conclusion

With Debian 12, OMV, and an old laptop + HDD, I now have a functional home NAS accessible over the network. OMV’s web interface makes management much easier than doing everything manually.


**References**

* [OpenMediaVault Docs](https://openmediavault.readthedocs.io/)