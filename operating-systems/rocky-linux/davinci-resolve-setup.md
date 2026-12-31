# DaVinci Resolve Studio on Rocky Linux 10

From a fresh install to a working Resolve Studio with AMD OpenCL.

<br/>

> [!info] Tested setup
> Rocky Linux 10.3 (GNOME), AMD Ryzen 9, Radeon RX 9060 XT 16 GB, ROCm 10.2.0 OpenCL.

> [!info] 
> AMD lists ROCm 10.2.0 for RHEL 10.3, not for Rocky 10. It worked on this machine, but it isn’t an officially supported combination.

<br/>

---

<br/>

## 1. Update the system

```bash
sudo dnf upgrade --refresh
```

```bash
sudo reboot
```

<br/>

---

<br/>

## 2. Enable repositories

Enable CRB, then add EPEL and RPM Fusion:

```bash
sudo dnf config-manager --set-enabled crb
```

```bash
sudo dnf install --nogpgcheck https://dl.fedoraproject.org/pub/epel/epel-release-latest-$(rpm -E %rhel).noarch.rpm
```

```bash
sudo dnf install --nogpgcheck https://mirrors.rpmfusion.org/free/el/rpmfusion-free-release-$(rpm -E %rhel).noarch.rpm https://mirrors.rpmfusion.org/nonfree/el/rpmfusion-nonfree-release-$(rpm -E %rhel).noarch.rpm
```

<br/>

> [!info] 
> These are the RPM Fusion instructions for RHEL 10. Note that `--nogpgcheck` skips signature verification for the packages being installed by that command.

<br/>

---

<br/>

## 3. Install AMD OpenCL

Add the ROCm repository (paste the whole block):

```bash
sudo tee /etc/yum.repos.d/amdrocm-stable.repo <<EOF
[amdrocm-stable]
name=ROCm 10.2.0
baseurl=https://stable.repo.amd.com/rocm/core/packages/rhel10/x86_64
enabled=1
gpgcheck=1
gpgkey=https://stable.repo.amd.com/rocm/gpg/packages.gpg
EOF
```

<br/>

Install, grant GPU access, and reboot:

```bash
sudo dnf clean all
```

```bash
sudo dnf install amdrocm-opencl10.2 clinfo
```

```bash
sudo usermod -a -G render,video $LOGNAME
```

```bash
sudo reboot
```

<br/>

> [!info]
> This uses the `amdgpu` driver built into Rocky. AMD’s separate driver wasn’t needed.

<br/>

---

<br/>

### Register the OpenCL library

On this system the package did not create the registration file, so `clinfo` showed 0 platforms. This fixes it:

```bash
sudo mkdir -p /etc/OpenCL/vendors
```

```bash
echo /opt/rocm/core-10.2/lib/opencl/libamdocl64.so | sudo tee /etc/OpenCL/vendors/amdocl64.icd
```

<br/>

---

<br/>

### Verify

```bash
clinfo | grep -i -E "number of platforms|number of devices|device name|board name"
```

> [!info]
> Expect 1 platform and 1 device (`gfx1200`, AMD Radeon RX 9060 XT).

<br/>

---

<br/>

## 4. Install DaVinci Resolve Studio

Download the Linux zip from Blackmagic Design into `~/Downloads`, then:

```bash
sudo dnf install libxcrypt-compat apr apr-util mesa-libGLU fuse fuse-libs libXt
```

```bash
cd ~/Downloads
```

```bash
unzip DaVinci_Resolve_Studio_*_Linux.zip
```

```bash
chmod +x DaVinci_Resolve_Studio_*_Linux.run
```

```bash
sudo SKIP_PACKAGE_CHECK=1 ./DaVinci_Resolve_Studio_*_Linux.run -i
```

<br/>

Launch from a terminal the first time so errors are visible, and activate your license:

```bash
/opt/resolve/bin/resolve
```

<br/>

---

<br/>

## 5. Confirm GPU use

In **Preferences → System → Memory and GPU**, leave processing mode and GPU selection on Auto. The mode should show OpenCL, with the RX 9060 XT listed.

To watch load while playing or exporting (`Ctrl+C` to stop):

```bash
watch -n 1 'cat /sys/class/drm/card*/device/gpu_busy_percent /sys/class/drm/card*/device/mem_info_vram_used'
```

<br/>

---

<br/>

## 6. Test your footage

Record a one-minute 1080p60 clip in OBS, then import, play and export it. A suggested export is QuickTime, DNxHR HQ, Linear PCM audio. This step depends on your recording codec and was not yet confirmed when this guide was written.

If audio is silent because it’s AAC, convert only the audio (needs `sudo dnf install ffmpeg`):

```bash
ffmpeg -i input.mkv -map 0 -c:v copy -c:a pcm_s16le output.mov
```

<br/>

---

<br/>

## Troubleshooting

|Problem|Fix|
|---|---|
|`libXt.so.6: cannot open shared object file` when launching Resolve (may mention USD.plugin)|`sudo dnf install libXt`|
|Another missing `.so` file|`dnf provides '*/NAME.so'`, then install the listed package|
|`clinfo` shows 0 platforms|Check the `.icd` file in section 3, then run `ldd` on the library and look for `not found`|
|1 platform, 0 devices|Run `groups` and confirm `render` and `video`. AMD’s `amdgpu` driver is the next thing to try|

<br/>

---

<br/>

### `symbol lookup error` mentioning glib, gio or pango

Move Resolve’s bundled GLib libraries aside (not needed on every system):

```bash
cd /opt/resolve/libs
```

```bash
sudo mkdir -p disabled
```

```bash
sudo mv libglib-2.0.so* libgio-2.0.so* libgmodule-2.0.so* libgobject-2.0.so* disabled/
```

<br/>

---

<br/>

### No window title bar or buttons

Press **Alt+Space** for the window menu (Move, Maximize and so on). Quit with **Ctrl+Q**.

<br/>

---

<br/>

## Optional: access NTFS drives

Rocky doesn’t include the `ntfs3` driver. Install NTFS-3G and reconnect the drive:

```bash
sudo dnf install ntfs-3g
```

If Windows left the volume hibernated, turn off Fast Startup in Windows and shut down fully.