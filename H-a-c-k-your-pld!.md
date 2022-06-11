# A step-by-step tutorial to hack your pld!
hacking = making a new admin user in windows and having the freedom to do anything

## Disclaimer
Be prepared to go to your school's computer lab and lie through your teeth about what you did if something goes wrong!

## Requirements
- A storage device with linux installed (there are many tutorials out there)
- A PLD

## Steps
### Get the bitlocker recovery key
1. Open chrome in windows
2. Sign in to microsoft via tinyurl.com/bitlockerK or account.activedirectory.windowsazure.com
3. Click on the top-left icon and enter the "View Account" section.
4. From there, enter `"My Devices"` from the sidebar at the left.
5. Uncollapse the first device entry, and click `"View bitlocker keys"` -> `"Show recovery key"`
6. Write down the bitlocker key, as you will need it later!

### Configuring the bios
(Skip this step if you have satisfied bitlocker!)
1. Restart the windows machine, and hold `F2` before the "Acer" screen appears
2. Enter the bios!
   - If you have already done this guide before, enter the password you previously set to access the menu!
   - The bios has the header of "InsydeH2O"
   - The controls are listed at the bottom of the screen
3. If this is the first time following the guide, go to `"Set Supervisor Password"` under the `"Security"` tab, and set a bios password that **YOU MUST REMEMBER AT ALL COSTS** 
   - This will allow you to change the secure boot mode
   - If you forget the password, you are **d o o m e d**
     - Save the password e v e r y w h e r e
     - Write/engrave it on your pld
4. Enable `"F12 Boot Menu"` in the `"Main"` tab to allow you to choose which device to boot from
5. Disable `"Secure Boot"` under the `"Boot"` tab to allow you to boot from devices outside of the Sh*tdows:tm: drive built into the PLD.
6. Select `"Exit saving changes"` under the `"Exit"` tab

### Selecting and booting linux
1. Hold down the `F12` button before the "Acer" screen appears
2. Select the one that isn't "Windows Boot manager"
   - What do i do if there isn't one?
     - Your linux install is broken. Try another distribution, or flash and boot from boot-repair linux on another USB drive to fix your linux drive's boot.
3. Congrats! The grub screen should appear!

### Apply hacks in linux
1. In linux, run:
   ```bash
   sudo apt install git dislocker
   git clone https://github.com/pldhacks/PldTool 
   cd PldTool
   sudo ./pld.py --nosleep --sticky-actions --leave-mount --bitlocker <INSERT BITLOCKER KEY HERE>
   cd windows-mnt/Windows/System32
   wget "https://download.mozilla.org/?product=firefox-latest-ssl&os=win64&lang=en-US" -O "ffoxinstall.exe"
   cd ../../../
   sudo ./pld.py --no-mount
   ```
2. Restart

### Boot windows again!
(Skip this step if you have satisfied bitlocker!)
1. Do the `F2` trick to get into the bios menu
   - Enter the password you previously set
2. Select `"Load setup defaults"`
3. Select `"Exit saving changes"` under the `"Exit"` tab

### Create new user in windows
1. Go to the login screen in windows
2. Spam the shift key and select command prompt from the spawned TUI menu
3. Type the following in the command prompt that pops up in order to create a new user:
   ```sh
   net user /add <USER> <PASSWORD>
   net localgroup Administrators /add <USER>
   shutdown /l
   ```
   **Before every login, you have to spam the shift key and readmin the created user!**
4. Log into your new account!
5. Use file explorer to copy \Windows\System32\ffoxinstall.exe to your downloads folder
6. Run ffoxinstall.exe to install firefox
7. Enjoy a b s o l u t e  f r e e d o m!

