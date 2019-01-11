The Nvidia graphics card causes a number of issues:
- random freezes
- freeze on resume from hybernate

Edit the following line in `/etc/default/grub`:

```
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash acpi_rev_override=1 acpi_osi=Linux nouveau.modeset=0 nouveau.runpm=0 mem_sleep_default=deep"
```

Then, run `sudo update-grub` and restart.

See https://github.com/JackHack96/dell-xps-9570-ubuntu-respin/wiki/Detailed-explanation-of-applied-tweaks