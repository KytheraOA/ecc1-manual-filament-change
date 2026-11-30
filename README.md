# Manual Filament Change Settings for Elegoo Centauri Carbon

For first-generation [Elegoo Centauri Carbon](https://wiki.elegoo.com/en/Centauri-carbon) printers _without_ the [Canvas](https://us.elegoo.com/products/canvas-for-centauri-carbon?_pos=2&_psq=canvas&_psid=16ddf68e5&_ss=e&variant=44479758925927) add-on.

There is a known issue with the manual filament change functionality for the Elegoo Centauri Carbon (ECC) ever since updates that followed the release of the multi-filament Canvas add-on. I do not pretend to understand what changed or why the impact is what it is. All I know is that, at some point, the ECC was no longer able to understand the commands to stop printing mid-layer for a manual filament swap.

> [!IMPORTANT]
> This was tested multiple times in ElegooSlicer v1.5.1.6. I do not know if it works (or is needed) in other forks of [OrcaSlicer](https://www.orcaslicer.com/).

## Manual Filament Change

1. Open ElegooSlicer.
2. Click the **Printer settings** button. <br> <img width="419" height="242" alt="image" src="https://github.com/user-attachments/assets/7f95cd47-c529-4e72-ab1f-fe349d25c2c5" />

3. Select the **Machine G-code** tab.
4. Paste this code into the **Change filament G-Code** field: 
```
;==========CC_CHANGE_FILAMENT_GCODE_CCB==========
;===== Manual filament change for non-CANVAS CC1 =====
M106 S0
M106 P2 S0
G1 Z{min(max_layer_z+3, printable_height+0.5)} F1200
T[next_extruder]
M600
;==========CC_CHANGE_FILAMENT_GCODE_CCE==========
```
5. Make sure `M600` is entered in the **Pause G-code** field.
6. The settings for **Change filament G-Code** and **Pause G-code** should look like this: <br> <img width="714" height="685" alt="image" src="https://github.com/user-attachments/assets/451ee325-374c-4ab1-8b50-e153d47f7f3a" />

7. Save the settings.

8. In **Process** > **Global** > **Multimaterial** settings, Make sure **Enable** is _unchecked_: <br> <img width="418" height="277" alt="image" src="https://github.com/user-attachments/assets/4e652de7-c25f-46c7-a3c2-ec1a6c0de3d2" />

9. Run a test print with a small primitive with a filament change added somewhere to verify that it works.
---

> [!NOTE]
> I figured out this G-code with the help of Atlassian's Rovo. It required a lot of troubleshooting and trial-and-error, but I could not have figured this out on my own.
