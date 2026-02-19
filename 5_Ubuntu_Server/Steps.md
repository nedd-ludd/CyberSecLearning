# UBUNTU SERVER 
<need picture(s)>
## CONTENTS
1. INTRO & BACKGROUND
2. SETUP & CHECKING
3. OS FLASHING & INSTALL
4. UPDATES & INITIAL HARDENING 

X. FUTURE STEPS

*Learning Steps*
1. Selecting server hardware
2. Choosing Right Ubuntu version
3. Security - buying second hand or refirb


## INTRO & BACKGROUND

I've always wanted to make a Plex media server for the films I have, 
Familiarise with linux and server install
Plex or Calibre library
Learn about security - project is security focused

<outling structure of document>

## 2. SETUP & CHECKING

Once receiving the PC, I set up with peripherals and booted with the preinstalled Windows 11 to check hardware and update BIOS/UEFI, and apply firmware updates if available.

Verified processor, with Virtualisation (disabled) and Hyper-V support.

Verified RAM 8GB @ 2133 MHz, form factor SODIMM 2/2 slots.

Verified Storage - single internal SSD (Disk 0) with a total capacity of ~111.77 GB (≈128 GB marketed). The disk is online and all partitions report a healthy status, using a standard UEFI/GPT layout consisting of an EFI System Partition (200 MB), a primary NTFS system partition (~110.85 GB), and a recovery partition (~743 MB). No additional disks or anomalies were observed.

Sanity Check:

went in bootmode
CSM was enabled - changed to disabled
Checked USB bootable


## 3. OS FLASHING & INSTALL

Balena Etcher
Inserted USB pressed F12 for boot menu and selected USB
Chose try install rather than HWE - keeps old and boring
Chose English (UK)
Used updated installer
Used English (UK) for lang and keyboard
Chose ubuntu server rather than minimized
No proxy
- Guided storage config:
    - Use entire disk - clear wipe windows
    - Set up this disk as an LVM group
    - Non encrypted

- Profile Setup:
  - Name: "Admin"
  - Server Name: "home-media"
  - User Name: "************"
  - Password: "************"

- SSH - Install OpenSSH server
- featured server snaps - None
- install and reboot


## 4. UPDATES & INITIAL HARDENING

Confirm on expected system (verifies context):
```
lsb_release -a
uname -r
hostnamectl
```
Patch state:
```
sudo apt update
sudo apt upgrade

```

### SSH

1. Add SSH key authentication
2. Verify key-based login works
3. Harden SSH config with settings:



| Setting                           | Required Value | Why it exists                      | Status |
| --------------------------------- | -------------- | ---------------------------------- | ------ |
| `PermitRootLogin`                 | `no`           | Blocks all root SSH access         | ⬜      |
| `PasswordAuthentication`          | `no`           | Eliminates password brute-force    | ⬜      |
| `PubkeyAuthentication`            | `yes`          | Allows SSH keys                    | ⬜      |
| `ChallengeResponseAuthentication` | `no`           | Disables keyboard-interactive auth | ⬜      |
| `UsePAM`                          | `yes`          | Required for logging & Fail2Ban    | ⬜      |
| `X11Forwarding`                   | `no`           | Removes unused attack surface      | ⬜      |
| `AllowUsers` *(optional)*         | `********`     | Restricts SSH to one user          | ⬜      |
| `MaxAuthTries` *(optional)*       | `3`            | Limits brute-force attempts        | ⬜      |
| `LoginGraceTime` *(optional)*     | `30`           | Shortens unauthenticated window    | ⬜      |



verification:

```
PS C:\Users\xxxxxxxxx> ssh -o PreferredAuthentications=password xxxxxxxxxxxx@192.168.0.156
xxxxxxxxxxxx@192.168.0.156's password:
```
This proved that the implementation of "PasswordAuthentication" in the sshd_config file wasn't working.


## Install Plex Media server

```
sudo apt install -y curl gnupg

```
```
sudo dpkg -i plexmediaserver*.deb

```


```
systemctl status plexmediaserver

```






## X. Future Steps

Containerisation
Upgrade from 22.04 to 24.04

1. Selecting server hardware
<WIP>
The primary consideration was cost. But..

2. Choosing right Ubuntu version
I could of chosen different OS but picked Ubuntu to start somewhere. The release cadence fell (project date of Feb 2026) so that my options were 22.04 and 24.04 LTS. I was unsure of what to choose so investigated the differences between 22.04 and 24.04 LTS, relative advantages and disadvantages. Mainly it came down to maturity vs modernity, with maturity being of slightly more appealing due to support of learning.

Oppertunities to learn about security concerns and limitations for "older" OSs?
Whats the difference between the 5.15 and 6.8 kernel.
What is 38% network throughput, how is this acheived?
What is the newer CPU GPU support?
What does 6.8 AppArmor uses SHA 256 instead of SHA1 mean?

That upgrade itself can also be an oppertunity for learning with:

- Config migration
- Service compatibility
- Risk assessment
- Rollback planning

3. Security - buying second hand or refirb

It occured to me that any second-hand hardware could come "pre-infected" with malware. I had to research this, and what I learnt was to think of it in terms of threat model and actors. I am not defending against a skilled attacker like a nation state that would go to the trouble of malicious firmware implants.

I would be defending against:

- Previous owner data
- OS-level persistence
- Misconfiguration
- Internet-borne attacks after install

Reinstalling the OS would restore trust (at the OS level) but there could well be bugs with the firmware.

4. Linux and install

What exactly is an image?
TBC
What is canonical?
Canonical Ltd is a UK based company that develops and maintains Ubuntu

What does CSM enabled mean, what implications for security does it have?

Prevents accidental legacy boot of the installer
Ensures:
GPT partitioning
EFI System Partition
Clean bootloader install
Matches modern enterprise practice

What does mirror location being tested mean?

5. Checks

Why is it important to confirm on expected system?
Is it important to know what everything means?


6. How does ssh keys work?
If have compromised laptop does that compromise server access?
