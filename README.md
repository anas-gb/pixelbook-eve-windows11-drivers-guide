# pixelbook-eve-windows11-drivers-guide

# 🔥 Pixelbook (EVE) Windows 11 Driver Recovery Guide

> Turning an unsupported Chromebook into a fully working Windows 11 machine.

---

## 🧠 Device Overview

* **Model:** Google Pixelbook (EVE – 2017)
* **CPU:** Intel Core i5-8200Y
* **GPU:** Intel UHD 615
* **Audio Stack:** Intel Smart Sound (SST) + I2S
* **Amplifier:** MAX98373
* **Codec:** Dialog DA7219

---

## 🚨 The Problem

After installing Windows 11:

* ❌ No speaker output
* ❌ Multiple “Unknown devices”
* ❌ I2S device errors
* ❌ ACPI\MX98373 not recognized
* ❌ Digital microphone not working
* ❌ Chromebook Keyboard HID warnings

Windows does **not** natively support the Pixelbook’s I2S + DSP audio architecture.

---

## 🧩 Root Cause

Pixelbook uses:

* Intel Smart Sound Technology (SST)
* I2S audio bus
* MAX98373 amplifier
* DA7219 codec

Windows generic HD Audio driver is **not compatible** with this setup.

The audio stack must be installed in the correct order.

---

## ✅ Working Driver Installation Order

Install drivers in this exact sequence:

1️⃣ **Intel Serial IO**
2️⃣ **Intel Smart Sound Technology (SST)**
3️⃣ **Google MAX98373 Audio Codec**
4️⃣ **Dialog DA7219 Codec**
5️⃣ Chromebook Keyboard HID (optional but recommended)

Reboot after major driver installs.

---

## 🔎 Key Hardware IDs

Examples encountered:

```
ACPI\MX98373
ACPI\INT34C3
```

If these appear under “Other devices” with warning icons, you’re missing SST or I2S drivers.

---

## 🎧 Verification Checklist

After installation:

* Device Manager → No warning icons under Sound
* “Google MAX98373 Audio Codec” visible
* “Dialog Semiconductor 7219 Codec” visible
* Speakers appear in Windows Sound settings
* Audio playback works

---

## ⚠️ Important Dual-Boot Tip

Disable **Windows Fast Startup**:

Control Panel → Power Options →
Uncheck “Turn on fast startup”

Fast startup can cause audio state conflicts when dual booting with Linux.

---

## 🐧 Bonus: Why Linux Works Instantly

Modern Linux (Kali, Debian, etc.) includes:

* SOF (Sound Open Firmware)
* AVS drivers
* I2S support out of the box

That’s why audio works immediately in Linux but not in Windows.

---

## 🛠 What This Repo Is

This repository is:

✔ A documentation guide
✔ A recovery walkthrough
✔ A reference for unsupported Chromebook Windows installs

This repository does **not** host proprietary driver files.

---

## 🚀 About The Author

Built while dual-booting Kali Linux and Windows 11 on Pixelbook.

If you’re into:

* Programming
* Cybersecurity
* System engineering
* Hardware debugging
* Turning “unsupported” into “working”

Check out my projects and builds:

👉 **[https://aznorix.fun](https://aznorix.fun)**

More dev + security content coming soon.

---

## 🧠 Final Note

If you’re running Windows on a Chromebook, expect:

* Manual driver work
* Debug sessions
* Weird ACPI devices
* But also serious learning

Sometimes the unsupported path teaches you more than the supported one.

