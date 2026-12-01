# # Flashing Instructions LunarisAOSP for Redmi 10C/10/Power(fog,wind,rain)
 
## Clean Flash

1. Reboot to bootloader

2. Flash boot

```bash
fastboot flash boot boot.img
```

3. Reboot to recovery

4. Format data

5. Sideload ROM zip

```bash
adb sideload /path/to/zip
```

6. If it asks for Yes/No prompt for installing additional packages, select No if you don't flash anything

7. Reboot

---

# Updating to a Newer Build (Dirty Flash)

1. Reboot to recovery

2. Sideload ROM zip

3. Reboot

---


# To Pass Integrity

1. Go to Settings > Singularity > System > Spoofing

2. First Fetch Pixel Beta fingerprint (any Latest/Canary)

3. Go to Tricky store and Import valid keybox

4. In Manage Target apps select these apps:
   - Play store
   - Play services
   - Google service frameworks

   Select Auto (or select whichever works fine) for all three

5. Then clear play store data (or just force stop) then check integrity and It will be passed if your keybox is valid

---
