# WhirlyOS

> A repository with this same name is hosted in https://build.opensuse.org/project/show/home:hiro_hamada:WhirlyOSLinux. It was an attempt to create WhirlyOS with openSuse before using Debian.

>[!WARNING]
>Today, this forked repository is now independent. 

A curated repository for building **WhirlyOS Linux**, based on Debian and elementaryOS.

> **Notice for RustGlade development:** Hoppers, a Pixar film that was released on March 6, 2026 is expected to release around summer to Disney+. After that, development will start.
> 
> **RustGlade is hosted on another GitHub repository.**
> 
> **Releases:** Both SoulFrame, MeiLite, SeaWave, and AstraShell are the only desktop editions developed, but were not released yet. They are only released as build scripts for Ubuntu/Debian distros.

> **Some packages may not show in WhirlyOS**, so I have to update the scripts to fix the problem.

> **Copyright Notice:** I forked this repository from hirohamada2014, who is the original owner of WhirlyOS. hirohamada2014 was my old GitHub account, but I moved to a new one and forked this repo.

WhirlyOS wraps a Linux base in a playful, ADHD-aware shell—complete with simple interfaces, and seamless access to browser-based learning tools across desktop and embedded platforms. It has the features of the screen time limit to keep you free from distraction and be healthy. 

## Surprise Notes for WhirlyOS

RustGlade (the proposed Rust edition of WhirlyOS) will have an independent repo, and also will be called Roen Linux.

> ### **Note:** Releases of WhirlyOS are made with Cubic (Custom Ubuntu ISO Creator)!
> 
> amd64 and i386 releases only!
>
> **Screen Time can be accessed anytime through /home/WhirlyOS/common-files/ and clicking screen-timer.sh to set a timer.**
> There has been some experimental features to setup a screen time feature for ADHD users. Note that there are some bugs in this script, so I'm trying my best to update. :)

## ARM architecture compatibility

For computers with ARM such as Raspberry Pi, WhirlyOS does not offer ARM images since the primary focus was on amd64 and i386. However, by around 2027, there will be ARM images released. This means that I have to use debootstrap to create an img file.
## Notes for other desktop environments:

For AstraShell, building may require an ElementaryOS ISO instead of a Debian ISO.

SeaWave (formely NotebookOS) will be based on BunsenLabs Linux (aka Crunchbang Linux.) 
IntellSpace will use LXDE as its desktop environment since it is more lightweight than LXQt.
New editions will expect to release around 2026

---

## 🐧 Base Distribution

> [!WARNING]
> Both WhirlyOS SoulFrame and MeiLite are already developed but not yet released, but other desktop editions are ongoing. Code has been regularly updated.

WhirlyOS is based on **Debian Stable** and **elementaryOS** (for AstraShell), ensuring:

- 🔒 Rock-solid reliability
- 📦 Access to thousands of packages via APT
- 🛠️ Easy customization and community support
- 🧩 Compatibility with most hardware

---

## 🎬 Motto

> **Find your spark. Find your way.**

Inspired by *Soul* (2020), this motto reflects WhirlyOS’s mission to help users discover their passion through technology.  
It is not an official Disney or Pixar tagline and is safe to use.

---
## Desktop Environments
> **Copyright Notice:** NotebookOS is renamed to SeaWave to prevent confusion with NotebookLM.
> **Note:** Only AstraShell is the desktop edition to be based on ElementaryOS since Pantheon may not work on Debian.

| **Edition Name** | **Desktop Environment** | **Inspired By** | **Notes** | **Why This Name?** | **Min. Specs (amd64)** |
|:--- |:--- |:--- |:--- |:--- |:--- |
| **SoulFrame** | GNOME | *Soul* | Dreamlike UI, celestial theme, Great Before aesthetics. | The fluid, abstract nature of GNOME feels like a bridge to the "Great Before." | 2 GB RAM, 20 GB Disk |
| **MeiLite** | XFCE | *Turning Red* | Fast, expressive, and lightweight. | XFCE captures the iconic 2002 Toronto computing vibe with modern speed. | 1 GB RAM, 10 GB Disk |
| **ZootopiaHub** | Cinnamon | *Zootopia 2* | Professional, sleek, and highly organized. | A "Metropolitan" layout that feels like the ZPD headquarters—polished and powerful. | 2 GB RAM, 15 GB Disk |
| **AstraShell** | Pantheon | *Elio* | Elegant, high-tech, and ambassador-class UI. | Based on the Communiverse station; a clean, sophisticated interface for planetary leaders. | 2 GB RAM, 15 GB Disk |
| **GladeDesktop** | Plasma Mobile | *Hoppers* | Nature-themed, adaptive, and touch-ready. | Built for "hopping" between devices seamlessly, matching the tech of the Glade. | 1 GB RAM, 8 GB Disk |
| **CommuniPoint** | Phosh | *Elio* | Galactic, mobile-first, and ultra-adaptive. | A simplified "communicator" interface perfect for tablets and small screens. | 1 GB RAM, 8 GB Disk |
| **ElementalDesk** | KDE Plasma | *Elemental* | Vibrant, customizable, and fluid. | Plasma’s effects perfectly mimic the interplay of Fire, Water, Earth, and Air. | 4 GB RAM, 25 GB Disk |
| **SeaWave** | Openbox | *Luca* | Minimalist, seaside calm, and ultra-light. | A "hand-drawn" minimal feel inspired by retro BunsenLabs and Italian summers. | 512 MB RAM, 5 GB Disk |
| **QuestLand** | Budgie | *Onward* | Adventurous, magical, and modern. | A perfect blend of traditional desktop layout with a modern, mystical "Quest" feel. | 2 GB RAM, 15 GB Disk |
| **IntellSpace** | LXQt | *Wall·E* | Futuristic, efficient, and low-resource. | Brings Windows 7-style efficiency back to life for older, "reclaimed" hardware. | 1 GB RAM, 8 GB Disk |
| **ClassicQuest** | MATE | *The Good Dinosaur* | Rugged, stable, and fossil-strong. | Based on GNOME 2 heritage; it is a "living fossil" that is unbreakably reliable. | 1 GB RAM, 8 GB Disk |
| **RustGlade** | COSMIC | *Hoppers* | Cutting-edge, Rust-based, and memory-safe. | The future of Linux. Experimental tech for the next generation of "Hoppers." | 2 GB RAM, 12 GB Disk |

---

## 🛠️ Core Educational Suite (The "Big Four")
Every WhirlyOS ISO comes pre-installed with:
* **GCompris-qt**: High-quality educational software suite.
* **Scratch 3**: Block-based coding for young creators.
* **TuxMath**: Arcade-style math practice.
* **TuxPaint**: The gold standard for open-source digital art for kids.
  
## 🎯 Goals

- 🧠 **Inspire creativity** through themed desktop environments based on beloved animated films
- 👨‍👩‍👧‍👦 **Support families** with built-in parental controls and screen time tools
- 💡 **Make computing magical** with custom UI elements, mascots, and cinematic flair
- 🐧 **Revive old hardware** with lightweight editions that run smoothly on low specs
- 🎨 **Celebrate diversity** in design, emotion, and user experience—just like Pixar’s characters
- 👨‍🎓 **For homeschooling, private and public schools** by giving educational tools (not in minimal) for help (without artificial intelligence)
  **Notes:** If anyone prefer doing homework (e.g. math) on physical notebooks, don't worry; you can use WhirlyOS for coding, or anything you can do in your computer as a technicial, or as exploring and surfing (with restrictions.)

---


## Features

- Minimal-clutter GNOME Shell with GDM login  
- Preinstalled learning apps: GCompris, Scratch, TuxMath, TuxPaint  
- Creative tools: GIMP, Mu Editor, MuseScore, VLC  
- Browser integrations for Google Classroom, Docs, Drive, YouTube Kids  
- Screen Time features  

---
## 📅 WhirlyOS Development Timeline (2025)

WhirlyOS is the latest chapter in a multi-year journey of OS experimentation and creativity. Here's how it evolved:

| **Year/Month** | **Phase** | **Platform & Tools** | **Key Developments** |
|-----------|-----------|----------------------|-----------------------|
| **2025** | WhirlyOS building | Debian Linux | - Preparing to build WhirlyOS <br> via Debian Linux <br>- I also have to create assets. |
| **2026** | Finally build scripts and ISOs | Debian Linux, elementaryOS, and BunsenLabs Linux | - Successfully made build scripts for these editions. |




> Notes for release: SoulFrame, MeiLite, AstraShell, and SeaWave build scripts are already released as of 2026.

## How to install 

## Linux:

- A linux distro (any linux distro work)
- BalenaEtcher or DD command

## Windows:

- Windows 10/11 (or any version. Make sure they are compatible)
- Rufus, BalenaEtcher, or Win32Imager

## MacOS:

- macOS 10.15 or newer
- BalenaEtcher

## To install WhirlyOS on Windows:

> [!WARNING]
> Install at your own risk, as improper installation may result in warranty void. The owner of this operating system is not responsible for any damage done to the computer. Make sure in case of emergency to do a clean install of the original operating system.

If you use dual boot, you have to shrink your drive and create a partition with it. Be careful as you may break your device. The creator and WhirlyOS are not responsible for any damage.

On Windows:

1. Download your bootable usb creator from its official website.
2. Download WhirlyOS official iso disk image from the repository releases
3. Open the bootable usb creator
4. On Rufus: select your USB drive, select ISO disk image, and click Start. On Etcher: Select your USB drive, select ISO disk image, and click Flash.
5. After writing WhirlyOS to USB, restart your computer.
6. Enter Boot Manager (e.g. Del, F10, F12)
7. If Secure Boot is enabled, you may need to disable it. Otherwise, you will have a security violation.
8. Follow the onscreen instructions to setup WhirlyOS.

On Linux:

> You can use Etcher or dd, but it is recommended to use Etcher, because dd is advanced.

1. Download Etcher from its official website and install it.
2. Install WhirlyOS disk image
3. Follow steps 3 to 4 in the Windows section.
4. Follow steps 5 to 8.

To write WhirlyOS using the dd command, type this:

```bash

sudo dd if=path/to/your/whirlyOS.iso of=/dev/sdx bs=4M status=progress conv=fsync

```

> Note: The disk image name may vary. Also, be careful as your flash drive might be sda or something. Type lsblk to check.

   

---

## Building the ISO or Image and turning a Linux distro into WhirlyOS

> **Note for building WhirlyOS**: We have only four build scripts for GNOME, XFCE, Openbox, and Pantheon. Please use only Linux distro isos that show either GNOME, XFCE, Openbox, or Pantheon desktop environments. Also, make sure your base ISO is based on either Debian or ubuntu, as we don't have an Arch or Alpine build script. You can also use any Linux distro based on either Debian or Ubuntu.
    
You can build your own WhirlyOS ISO if you want to, with just these following tools:

- A Linux distribution (choose those based on Ubuntu or Debian) or Windows Subsystem for Linux and WSLg (if on Windows 10/11)
- Cubic (Custom Ubuntu ISO Creator)
- Any Linux ISO (use the latest version for security)

You can turn a Linux distro into WhirlyOS as well!

To build WhirlyOS:

For Windows:

1. Make sure you have WSL2 installed. If not, hold Windows Key + R, type "optionalfeatures", and it will redirect to the Optional Features program. Find Windows Subsystem for Linux and Virtual Machine Platform and select them all. Click OK then wait. You might have to restart your computer after. (Make sure you have WSLg.)
2. After restart, login and go to Microsoft Store. Find a Linux distro (Ubuntu or Debian) and install. You can setup this distro on WSL.
3. Now after you setup, go to your browser and download Cubic. You can follow its instructions in its GitHub repository: https://github.com/PJ-Singh-001/Cubic.
4. You also have to download a Linux ISO as well so you can use it to customize.
5. Open Cubic and then follow the instructions. Point the program to the location where you download the Linux ISO.
6. Fill the information needed (you can customize whatever you want.) When you click Next after filling everything, you will be be redirected to the terminal as root.
7. On the terminal, type this command to install Git so you can clone the WhirlyOS repository:
``` bash
apt install git -y
```
Then type this command:
``` bash
git clone "github.com/22soulfan/WhirlyOS.git"
```
8. Point the terminal to the clone repository by typing this:
``` bash
cd WhirlyOS/
```
9. To make the build script executable type this:
``` bash
chmod +x build-gnome.sh
```
10. Now type this command to start the build:
``` bash
sudo ./build-gnome.sh
```
11. After everything has been done, click Next to exit the terminal and proceed to the compression settings.
12. It is recommened to select lz4 and gzip.
13. After the instructions, you now have a WhirlyOS based on any Linux distro!

For Linux, you can follow the same instructions which are in steps 3-13.

> **Note:** You can build AstraShell, but instead of a Debian disk image, use only an ElementaryOS disk image as it works better with Pantheon. Just follow steps 3-13 with an ElementaryOS ISO.


---

## Origin of WhirlyOS

> NOTE: PixOS has wallpapers that show the PixOS bots.

The project first started in around 2025 as PixOS. It was supposed to be based on openSUSE Tumbleweed, and also provide a Pixar-inspired and educational Linux distro. It was collaborated by a developer along with an AI chatbot named Microsoft Copilot to create scripts for the build. The distro is inspired by Pixar movies, and also has AI bots like Pixi, Luxi, Pando, or Eva. 

PixOS was first built on Open Build Service. It contains the AI chat Python programs, and also the wallpaper assets. The problem was about broken builds, and also due to worries of copyright issues, the project was renamed to **WhirlyOS**.

WhirlyOS was still based on openSuse Tumbleweed, and still faced tech problems so with help from Microsoft Copilot, the developer created a yml workflow script to create the Linux distro, which soon failed. So the developer moved the distro to Debian after problems with the building process, and also broken builds; it was using Open Build Service to build the ISO. The project was collaborated along with some AI chatbots, often Google Gemini, to create build scripts. Some fixes are been ongoing due to some missing software or other bugs like the wallpaper itself. Right now, **WhirlyOS** is now being built with Cubic (Custom Ubuntu ISO Creator) to provide an easy way to build the distro.

AI integration in **WhirlyOS** is cancelled, because of the risk of some mistakes, as predicted. We now don't need to use AI on this operating system, because it is experimental, and may affect either the system or everything itself and also increase the file size.

There are still problems with Live Debian isos and packages.

---

## Other WhirlyOS seperate repositories

RustGlade will have its own repository since it is not based on Debian, but Pop!_OS. The reason for this, is that COSMIC is only support on Pop!_OS, and that would be impossible to install on Debian. However, Pop!_OS is based on Ubuntu, which is based on Debian, so WhirlyOS might still work with Pop!_OS. After the Disney+ release of Hoppers, I'm going to release a build script for RustGlade. Sorry for the inconvenince! :(

## Repositories similar to WhirlyOS
- **Lynux Webs** <em> alias </em> **ArryanOS** (a fork of PyLinux)
  Link: https://github.com/22soulfan/Lynux-Webs

  Lynux Webs is a fork of PyLinux and it is designed as a simulated Linux terminal that feels real. In a few years, it will evolve into a Linux distribution based on Arch Linux, and will serve as a DreamWorks inspired Linux distro.

 - **Octopus11** (based on Windows 11)
   Link: coming soon

   Octopus11 is a customized Windows 11 inspired by the DreamWorks movie Ruby Gillman, Teenage Kraken (2023) and serves as an inspired DreamWorks Windows 11. There are two ISOs, one that is Windows 11 and the other based on Windows 11 with Tiny11Builder used to create the Tiny11.iso to create the base for Octopus11 and customized with NTLite.

- **OpenMyriad** (a fork of LiberNT)
  Link: coming soon on around early 2027

  OpenMyriad is a WhirlyOS alternative and inspired by Soul(2020).  Also an alternative to Tiny11 by NTDEV and Windows 11. It includes minimal AI integration for just security, no bloatware and tememetry, and has safe programmed AI chatbots (applies only to full ISOs.)

## Attempts on WhirlyOS

I made attempts to use other Debian-based distros like ZorinOS.

## License

WhirlyOS is open-source under the MIT License. Anyone can fork this repo.

# If you want PixOS...

A repository in Open Build Service has this repo. Check out here: https://build.opensuse.org/project/show/home:hiro_hamada:pixos_educational.

> Note that this is now an empty project.

