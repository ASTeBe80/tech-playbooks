# Android Backup & Cleanup via ADB

## Overview

This document defines a **reliable, repeatable workflow** to:

* Extract WhatsApp media and user data
* Verify backup integrity
* Safely clean device storage

Designed for **Windows + ADB (platform-tools)**.

---

# 1. Setup

## 1.1 Enable Developer Mode (Phone)

```
Settings → About Phone → Tap "Build Number" 7 times
```

## 1.2 Enable USB Debugging

```
Settings → Developer Options → USB Debugging → ON
```

## 1.3 Connect Device

* Use USB cable
* Set mode: **File Transfer (MTP)**

---

# 2. Verify ADB Connection

```bash
adb devices
```

### Case 1: Unauthorized

```
device_id    unauthorized
```

→ Accept prompt on phone

### Case 2: Connected

```
device_id    device
```

Proceed only in this state.

---

# 3. Locate WhatsApp Media

```bash
adb shell ls /sdcard/Android/media/com.whatsapp/WhatsApp/Media
```

Expected folders:

* WhatsApp Images
* WhatsApp Video
* WhatsApp Documents
* etc.

If empty → incorrect path or no media.

---

# 4. Backup WhatsApp Media

## ⚠️ Path Handling Rule

* Avoid spaces OR use quotes
* Ensure destination exists

### ❌ Incorrect

```bash
adb pull -a /sdcard/... F:\Ashu\Phone backup\17mar26\adb
```

### ✅ Correct

```bash
adb pull -a /sdcard/Android/media/com.whatsapp/WhatsApp/Media "F:\Ashu\PhoneBackup\17mar26\adb"
```

### Output Example

```
17430 files pulled, 0 skipped
```

---

# 5. Backup Core User Data

## 5.1 Camera (DCIM)

```bash
adb pull -a /sdcard/DCIM "F:\Ashu\PhoneBackup\17mar26\adb"
```

## 5.2 Downloads

```bash
adb pull -a /sdcard/Download "F:\Ashu\PhoneBackup\17mar26\adb"
```

---

# 6. (Optional) Backup WhatsApp Chats

## 6.1 Create Local Backup (on device)

```
WhatsApp → Settings → Chats → Chat backup → Back up
```

## 6.2 Pull Database

```bash
adb pull -a /sdcard/Android/media/com.whatsapp/WhatsApp/Databases "F:\Ashu\PhoneBackup\17mar26\adb"
```

---

# 7. Verification (MANDATORY)

## 7.1 Size Check

* Compare total size (expected vs actual)

## 7.2 File Integrity

* Open:

  * 5–10 images
  * 3–5 videos (seek inside)

## 7.3 Large File Check

* Validate large videos (>50MB)

---

# 8. Cleanup via ADB

⚠️ Irreversible. Execute only after verification.

## 8.1 Delete WhatsApp Media

```bash
adb shell rm -r /sdcard/Android/media/com.whatsapp/WhatsApp/Media
```

## 8.2 Delete Camera Photos

```bash
adb shell rm -r /sdcard/DCIM/*
```

## 8.3 Delete Downloads

```bash
adb shell rm -r /sdcard/Download/*
```

---

# 9. Alternative: Factory Reset (Preferred)

```
Settings → System → Reset → Erase all data
```

### Advantages

* Removes hidden/system junk
* Clean state
* Lower risk vs manual deletion

---

# 10. Common Errors

## 10.1 `unauthorized`

→ Accept USB debugging prompt

## 10.2 `No such file or directory`

Cause:

* Invalid destination path
* Spaces not quoted

Fix:

* Use quotes
* Verify path exists

## 10.3 Slow transfer

* Expected for large datasets
* Do not interrupt prematurely

---

# 11. Best Practices

* Always use `adb pull` (never move)
* Re-run pull to recover missed files
* Keep device unlocked during transfer
* Avoid cable disturbance
* Do not verify mid-transfer

---

# 12. Recommended Backup Structure

```
F:\Ashu\PhoneBackup\17mar26\
    adb\
        Media\
        DCIM\
        Download\
        Databases\
```

---

# 13. Quick Command Reference

```bash
adb devices

adb shell ls /sdcard/Android/media/com.whatsapp/WhatsApp/Media

adb pull -a /sdcard/Android/media/com.whatsapp/WhatsApp/Media "<DEST>"

adb pull -a /sdcard/DCIM "<DEST>"

adb pull -a /sdcard/Download "<DEST>"

adb pull -a /sdcard/Android/media/com.whatsapp/WhatsApp/Databases "<DEST>"

adb shell rm -r /sdcard/Android/media/com.whatsapp/WhatsApp/Media
adb shell rm -r /sdcard/DCIM/*
adb shell rm -r /sdcard/Download/*
```

---

# Final Notes

* This workflow is **idempotent**: re-running pull is safe
* Backup first, delete later — never reverse
* Prefer factory reset for complete cleanup

---
