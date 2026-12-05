===============================================================================

            U B U N T U   W O R K S T A T I O N   S E T U P   -   v1

                Crafted with love by MUHAMMAD ALI SIDDIQUI

        One-shot post-install setup for Ubuntu Desktop workstations

===============================================================================


WHAT IT IS
----------
ubuntu-install_v1.sh is a single bash script you run once, right after
installing Ubuntu on a laptop or PC. It applies the standard company setup
in 16 steps: updates, security, printer, apps, disk encryption unlock,
app installation rights for FreeIPA users and the default dock.

The screen shows a banner, a step card with a progress bar for every step,
live spinners, and a summary table at the end. The full output of every
command is saved to a log file.


SUPPORTED SYSTEMS
-----------------
  Ubuntu Desktop 22.04 and 24.04 (GNOME / GDM), 64-bit (amd64).
  VS Code also works on arm64; Chrome and FortiClient are amd64 only.


BEFORE YOU START
----------------
  1. Install Ubuntu (with disk encryption / LUKS if the laptop needs it).
  2. Copy these files to a USB stick:
        ubuntu-install_v1.sh
        forticlient_vpn_7.4.3.5411_amd64.deb   (FortiClient installer)
  3. Connect the laptop to the network (cable or Wi-Fi). If there is no
     internet, the script shows a notice and WAITS - it continues by
     itself as soon as the connection works.


QUICK START
-----------
  Open a terminal in the USB stick folder and run:

        sudo bash ubuntu-install_v1.sh

  Press Enter to start (Ctrl+C to cancel). At the end you are asked
  whether to reboot - a reboot activates the login screen and disk
  auto-unlock changes.


WHAT IT DOES (16 STEPS)
-----------------------
   1. System update       apt update, upgrade, autoremove, autoclean
   2. Timezone & time     Asia/Dubai + automatic network time sync
   3. Security updates    unattended-upgrades installs security patches daily
   4. Root password       set from a SHA-512 hash, root account unlocked
   5. vim                 terminal text editor
   6. GDM root login      root allowed on the graphical login screen
   7. OpenSSH server      remote access to the workstation, root login allowed
   8. Printing            cups + system-config-printer
   9. Network printer     G18-Printer (10.65.10.41) added and set as default
  10. Google Chrome       official .deb from Google (updates via Google repo)
  11. VS Code             official .deb from Microsoft (updates via Microsoft
                          repo), ready for EVERY user incl. FreeIPA users:
                          app menu, dock icon and the "code" command
  12. FortiClient VPN     installed from the .deb on the USB stick
  13. Clevis TPM2         encrypted disk unlocks automatically at boot
  14. Mattermost          mattermost-desktop (snap)
  15. App install rights  FreeIPA users can install apps (see below)
  16. Dock favorites      Chrome, VS Code, Mattermost, Terminal in the dock
                          of every user (default only - users can change it)

If one step fails, the script reports it, carries on with the next step
and lists the failed steps in the summary. Fix the problem and run the
script again - steps that already worked are not applied twice.


APP INSTALLATION FOR FREEIPA USERS (STEP 15)
--------------------------------------------
FreeIPA users are not local administrators. After this step every user
logged in at the laptop can install applications WITHOUT a password and
WITHOUT getting root or sudo rights.

  App Center
     .deb apps from the signed repositories install without a password.
     Snaps in App Center still ask for an admin password (snap
     permission cannot be limited safely - it would allow root).

  Terminal
     app-install vlc gimp      install apps (.deb from the repositories,
                               otherwise from the Snap Store)
     app-remove vlc            remove an app again

  What is NOT allowed (refused with a message):
     - options, versions, file paths or .deb/.snap files - app NAMES only
     - an install that would remove other packages
     - removing apps that were not installed with app-install (system
       software such as sssd, FortiClient, Chrome stays protected)
     - a removal that would take other packages with it
     - "sudo" for anything else

  Note: users can install any package from the configured repositories
  (including server software). It does not give root, but ask IT if only
  approved apps should be allowed (allowlist).

  Files used:
     /usr/local/bin/app-install, /usr/local/bin/app-remove   user commands
     /usr/local/sbin/app-manage                              checked helper
     /etc/sudoers.d/app-install-rights                       helper only
     /etc/polkit-1/rules.d/60-app-install-rights.rules       (24.04)
     /etc/polkit-1/localauthority/50-local.d/
                              60-app-install-rights.pkla     (22.04)
     /var/lib/app-install/installed.list     apps installed with app-install


SETTINGS (TOP OF THE SCRIPT)
----------------------------
  ROOT_PASSWORD_HASH   root password as SHA-512 hash, create a new one with:
                          openssl passwd -6
  TIMEZONE             Asia/Dubai
  DOCK_APPS            apps in the default dock (.desktop file names)
  PRINTER_IP           10.65.10.41
  PRINTER_NAME         G18-Printer
  LUKS_PASSPHRASE      current disk-encryption passphrase (Clevis needs it once)
  CLEVIS_TPM2_CONFIG   '{}' = no PCR check, '{"pcr_ids":"7"}' = stricter
  FORTICLIENT_DEB      FortiClient file name on the USB stick - to upgrade,
                       put the new .deb on the USB, change the name, re-run


LOG FILE
--------
  /var/log/ubuntu-install.log     full output of every command (root only)


TESTING AFTER THE SETUP
-----------------------
  - Reboot: the disk unlocks without the passphrase, root can log in at GDM.
  - Log in as a FreeIPA user:
       * Chrome, VS Code, Mattermost and Terminal are in the dock
       * "code --version" works in the terminal
       * App Center installs a .deb app (e.g. VLC) without a password
       * "app-install htop" and "app-remove htop" work
       * "app-remove sssd" is refused
  - Print a test page on G18-Printer.


SAFETY
------
  - Config files the script edits are copied to <file>.bak first.
  - The sudoers rule is checked with visudo before it is put in place.
  - Nothing is applied twice - running the script again is safe.


FILES IN THIS FOLDER
--------------------
  ubuntu-install_v1.sh                          the current script (use this)
  ubuntu-install_v1.sh.backup1_20261202-200022  before VS Code was added
  ubuntu-install_v1.sh.backup2_20261202-201029  before app install rights
  ubuntu-install-readme.txt                     this file


===============================================================================
                Crafted with love by MUHAMMAD ALI SIDDIQUI
===============================================================================
