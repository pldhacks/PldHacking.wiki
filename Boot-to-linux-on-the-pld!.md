# A step-by-step tutorial to boot linux on the PLD!
## Disclaimer
Be prepared to go to your school's computer lab if something goes wrong!

## Requirements
- A storage device with linux installed (there are many tutorials out there)
- A PLD

## Notes
These steps are for booting linux once, not permenantly! Every step besides Configuration[3] must be repeated each run!

## Steps
### Configuring the bios
1. Restart the windows machine, and hold `F2` before the "Acer" screen appears (Or shutdown and start button, if you dont want to hack the pld)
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
7. Go to the [booting section](#selecting-and-booting-linux)

Now, Windows will refuse to start, because of a bitlocker error (Can be fixed later by hacking the pld)

### Selecting and booting linux
1. Hold down the `F12` button before the "Acer" screen appears
2. Select the one that isn't "Windows Boot manager"
   - What do i do if there isn't one?
     - Your linux install is broken. Try another distribution, or flash and boot from boot-repair linux on another USB drive to fix your linux drive's boot.
3. Congrats! The grub screen should appear!

### How to boot windows again? (Not needed if bitlocker is disabled already)
1. Do the `F2` trick to get into the bios menu
   - Enter the password you previously set
2. Select `"Load setup defaults"`
3. Select `"Exit saving changes"` under the `"Exit"` tab

Done!