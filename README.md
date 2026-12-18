# Getting your MPC ready for external plugins (common to all plugins)

[日本語](README.ja.md)

This guide covers the setup that every MPC plugin by veltrea needs.
For how to use each plugin, see that plugin's own manual.

This guide keeps two terms apart:

- **Install**: copy the plugin folder into the `VST2 Plugins` folder on a drive. You do this once per plugin
- **Load onto a track**: on the MPC screen, choose the plugin in a track's plugin field or insert slot. You do this for each track that uses the plugin

There are four steps. Do them in order.

1. Check the MPC OS version. Update it if it is older than 3.10.1
2. Turn on external plugins in the MPC settings (two switches)
3. Install the plugin (copy its folder into the `VST2 Plugins` folder on a drive)
4. Load the plugin onto a track

## External plugins are not supported by Akai. Save your work often

- Akai (inMusic) does not support third-party plugins. If a plugin causes a problem, Akai support cannot help
- A plugin runs inside the MPC software. A faulty plugin can freeze the MPC
- Test plugins thoroughly at home before using them live

## Which models work

- **Works**: MPC standalone units that run MPC OS 3.10.1 or later (MPC One, MPC Live, MPC X, MPC Key and others)
- **Does not work**: MPC Sample
- The author has tested only the MPC One

## 1. Check that the MPC runs OS 3.10.1 or later

The setting for external plugins arrived in MPC OS 3.10.1. Older versions do not have it.

**To see the current version**

1. Press the **Menu** button. The main menu below opens
2. Tap the **>** mark at the right edge (red frame) to go to the second page of the menu

   ![The first page of the MPC menu. The > mark at the right edge is framed in red](images/menu_page1.png)

3. Tap **PREFERENCES** (the gear icon) in the top row of the second page

   ![The second page of the MPC menu. PROJECT and PREFERENCES are in the top row](images/menu.png)

4. Preferences opens on the **INFO** tab. The number under "MPC 3 Firmware" is the MPC OS version. Here it is 3.11.0

   ![The INFO tab in Preferences, showing 3.11.0 under MPC 3 Firmware. The serial number is hidden](images/preferences_info.png)

The **UPDATE** button at the bottom right is used for updating the OS, in the next section.

### If it is older than 3.10.1, update the MPC OS

There are three ways. All are Akai's official procedures (source at the end of this section).

**Save your projects and samples before updating.** Do not switch the MPC off during the update.

#### Method A: connect the MPC to the internet and update on the device

The easiest way. The MPC must already run MPC OS 2.10 or later.

- The original MPC One connects with a **network cable** from the Ethernet port on the back to your router. The original MPC One has no Wi-Fi
- MPC One+, MPC Live, MPC X and MPC Key can also use Wi-Fi

Steps:

1. Open **Menu** → **Preferences**
2. With a cable, check on the **Ethernet** tab that the status is "connected". With Wi-Fi, connect on the **Wi-Fi** tab
3. Open the **Info** tab
4. Press **UPDATE** at the bottom of the screen and choose **Online Update**
5. If a newer version is found, press **Update Now**, then **Shut Down**
6. The MPC restarts and installs the update. It starts normally when finished

#### Method B: update from a USB drive

1. Download the USB update file (a file ending in `.img`) from Akai's website
2. Put it at the top level of a USB drive (not in a folder). Use an empty drive formatted as FAT32 or exFAT, 1 GB or larger
3. Eject the drive from the computer and plug it into the MPC
4. Open **Menu** → **Preferences** → **Info**
5. Press **UPDATE** and choose **USB Drive Update**
6. When asked, press **UPDATE**. The screen shows "Updating Firmware" and the MPC restarts when finished

#### Method C: update with the updater app on a computer

1. Download the Mac or Windows updater from Akai's website and start it
2. Connect the MPC to the computer with a USB cable and switch the MPC on
3. On the MPC, open **Menu** → **Preferences** → **Info**
4. Press **UPDATE** and choose **Switch to Update Mode**. The MPC restarts in update mode
5. In the updater on the computer, press **Update MPC**. It takes a few minutes; the MPC restarts when finished

Update files are available from [Akai's MPC download page](https://www.akaipro.com/) or from inMusic Software Center (Akai's app for installing its software).

Source: [Akai Pro MPC Firmware Update Walkthrough (Akai official support)](https://support.akaipro.com/en/support/solutions/articles/69000816160-akai-pro-mpc-firmware-update-walkthrough)

## 2. Turn on both switches in the MPC settings

**If either switch is off, plugins do not appear in the list.** This is the step people miss most often.

1. Press the **Menu** button, tap the **>** mark to go to the second page, and tap **PREFERENCES** (as in step 1)
2. Scroll the left column down until **ENHANCEMENTS** appears, and tap it

   ![Preferences with the left column scrolled down. ENHANCEMENTS is second from the bottom (red frame)](images/preferences_enhancements_item.png)

3. The "ENHANCEMENTS (BETA)" list appears on the right. Tick the top two:
   - **ENABLE ENHANCEMENTS**
   - **EXTERNAL PLUGIN SUPPORT**

   ![The ENHANCEMENTS (BETA) list with ENABLE ENHANCEMENTS and EXTERNAL PLUGIN SUPPORT ticked and framed in red](images/enhancements.png)

- If you cannot find these settings, the MPC OS may be older than 3.10.1. Go back to step 1 and check the version
- Tap the (i) to the right of an item to read its description. The one for EXTERNAL PLUGIN SUPPORT says that external plugins are loaded from the "VST2 Plugins" folder, that inMusic does not test or support them, that a faulty plugin can freeze the MPC, and that you should save often

![The (i) description of EXTERNAL PLUGIN SUPPORT](images/info_external_plugin_support.png)

### The other items are not needed for plugins

Plugins need only the two items above. Turn on the others only if you want them.
These summaries come from the MPC's own (i) descriptions.

- **SCREENSHOTS**: save the screen as a PNG picture by pressing the four bank buttons (A, B, C and D) together. Hold Shift as well to choose the folder
- **UNLIMITED AUDIO/PLUGIN TRACKS**: removes the separate limits on audio tracks and plugin tracks; the overall track limit stays. Too many tracks can cause dropouts or freezes. A project saved with more tracks than the usual limit loses the extra tracks when opened with this switched off
- **UNLIMITED PLUGIN INSTANCES**: removes the limit on how many copies of a synth or effect can run at once. Too many can cause dropouts or freezes
- **ADVANCED AUDIO SETTINGS**: adds the audio buffer size and a latency adjustment to the Audio tab. They appear after a restart
- **REMOTE SCREEN**: lets a computer watch, and operate with a mouse or keyboard, the MPC screen in Remote Screen Viewer (an Akai app). A password is created when you switch it on. The picture is not encrypted, so use it only on a network you trust
- **NETWORK SMB FILE SHARE**: shares the MPC's drives over the network so a computer can copy files without cables. Without a password, anyone on the network can delete files. Use it only on your home network and switch it off afterwards
- **DEVELOPER PANEL**: for developers. It gives direct access to the MPC's system; misuse can stop the MPC from starting. Leave it off if you only use plugins
- **UNVERIFIED CONTROLLER SCRIPTS**: allows controller scripts (settings files for using external devices with the MPC) that inMusic has not verified. Use only scripts from sources you trust
- **LAUNCHERS** and **MOUSE POINTER**: their descriptions have not been captured yet

## 3. To install a plugin, copy its folder into `VST2 Plugins` on a drive

1. Unzip the plugin's zip file on your computer
2. Find the folder named `<maker> - VST - <plugin name>` (for example `veltrea - VST - Khaki Synth`)
3. Connect an MPC drive to the computer. It can be an SD card, a USB drive or the MPC's internal drive
4. Create a folder named `VST2 Plugins` at the top level of the drive, or use the one that is already there
5. Copy the folder from step 2 into `VST2 Plugins` as it is

```
(top of the drive)
└ VST2 Plugins
   ├ veltrea - VST - Khaki Synth
   │  ├ plugin.json
   │  ├ version.xml
   │  └ VST
   └ (other plugin folders go here too)
```

**Common mistakes**

- Spell `VST2 Plugins` exactly, with one space. `VST2Plugins` or `VST Plugins` will not be read
- Do not rename the plugin folder. The MPC finds the plugin by this name
- Do not nest the folder twice, as in `VST2 Plugins/veltrea - VST - Khaki Synth/veltrea - VST - Khaki Synth/`. It is right when `plugin.json` sits directly inside `VST2 Plugins/<plugin folder>/`

On the MPC, the internal drive appears as "User", and an SD card or USB drive appears under its own name. In the left column below, "User" is the internal drive and "mpc-one-sd" is an SD card.

![The MPC Load screen. The left column lists User and mpc-one-sd](images/drives.png)

## 4. To load a plugin onto a track, double-tap the track name in the Track Mixer and choose it in the PLUGIN field

For first-time users, loading from the Track Mixer is probably the easiest way.

**Open a project (the song data) first.** Without an open project, the Track Mixer has no tracks to edit.

- To use the plugin in a project you already have, open that project first
- To start fresh, create a project with **NEW PROJECT** at the bottom right of the first menu page (visible in the picture for step 2)

1. Insert the drive in the MPC. If the plugin does not appear, restart the MPC
2. Press the **Menu** button and tap **TRACK MIXER**

   ![The menu screen with TRACK MIXER framed in red](images/menu_track_mixer.png)

3. The Track Mixer opens. Double-tap the name of the track to load the plugin onto (here track 4, "Plugin 001", framed in white). An instrument plugin goes on a plugin track

   ![The Track Mixer. The name of track 4, Plugin 001, is framed in white](images/track_mixer.png)

4. A window titled **TRACK SETTINGS** opens. In the middle of it is a field with a small **PLUGIN** label at its top left (the **PRESET** field is to its right). Double-tap this field. A single tap only puts a red frame around it; it does not open the list
   - If you cannot see the PLUGIN field, scroll the window up or down with your finger

   ![The TRACK SETTINGS window. The PLUGIN field has a red frame](images/track_settings.png)

5. The plugin list opens. Open **External Plugins**; plugins are grouped by maker. Choose the plugin and tap **SELECT**

   ![The plugin list opened from the Track Mixer. Khaki Synth is selected under External Plugins → veltrea, and SELECT at the bottom right is lit while pressed](images/track_mixer_plugin_list.png)

6. Tapping SELECT loads the plugin onto the track and returns you to the Track Mixer, on the tab you had open before TRACK SETTINGS: VOLUME, SENDS or EFFECTS. The screen below was reached from the EFFECTS tab

   ![The Track Mixer after tapping SELECT, with the EFFECTS tab selected](images/track_mixer_after_select.png)

An effect plugin goes in a track's insert slot (where effects are added to a track). Choose it from the same **External Plugins** list.

### You can also load an instrument plugin from Track View

1. In Track View, select the track and double-tap its plugin field. Below, the plugin field of track 4 shows "Khaki Synth"

   ![Track View. The plugin field of track 4 shows Khaki Synth](images/track_view.png)

2. The plugin list opens. Choose the plugin under **External Plugins** and press **SELECT**

   ![The plugin list. External Plugins → veltrea contains Acid Line, FM Bank Player, FM Chip and Khaki Synth](images/plugin_list.png)

## If a plugin does not appear, check these

Check them in order.

1. Is the MPC OS 3.10.1 or later? (Preferences → Info)
2. Are both ENHANCEMENTS switches on?
3. Is `VST2 Plugins` spelled correctly, at the top level of the drive?
4. Is the plugin folder nested twice?
5. Did you restart the MPC after inserting the drive?

## To uninstall a plugin, delete its folder. Do the same if the MPC freezes

- Delete the plugin's folder from `VST2 Plugins`
- Projects that used the plugin still open, but without its sound
- If the MPC freezes, or freezes every time it starts, delete the plugin folder and restart the MPC
