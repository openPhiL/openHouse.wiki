# Master Bedroom Lights

![OpenHouse MasterBedroom Lights](https://raw.githubusercontent.com/openPhiL/openHouse/master/Wiki_images/openHouse_MasterBedroom_Lights.png)

## The Master Bedroom has the following lights installed
(see details in the repository file [OpenHab_Config/items/masterbedroom_lights.items](https://github.com/openPhiL/openHouse/blob/master/OpenHab_Config/items/masterbedroom_lights.items))

---
    item name:   Masterbedroom_Lights_Ceiling
    description: Philips Hue Lightstrip
---
    item name:   Masterbedroom_Lights_Vanity_Mirror
    description: Standard vanity lights connected via Sonoff
---
    item name:   Masterbedroom_Lights_Bed_PhiL
    description: Philips Hue Go
---
    item name:   Masterbedroom_Lights_Bed_Natascha
    description: Philips Hue Go
---
    item name:   Masterbedroom_Lights_Wardrobe
    description: Standard lights between the shelfs and spots on the wardrobe connected via Sonoff
---

## Master Bedroom Light Rules
(see details in the repository file [OpenHab_Config/rules/masterbedroom_lights.rules](https://github.com/openPhiL/openHouse/blob/master/OpenHab_Config/rules/masterbedroom_lights.rules))

---
    Rule:           Turn on bedroom ceiling lights when movement in the dark
    Description:    If it is too dark and somebody is moving in the Master bedroom, turn on the lights.
                    The lights should be colored depending on the situation. 
                    - In the morning, energetic
                    - in the evening, smooth
                    - in the night or if someone is sleeping, night-lights
                    - the rest of the day, bright
---
    Rule:           Lights when Alarm is about to go off
    Description:    10min before the alarm goes off, turn on the ceiling lights on low and make them energetic slowly.     
---
    Rule:           Vanity lights
    Description:    Turn on the lights if somebody is sitting there, turn off afterwards
---
    Rule:           Wardrobe lights
    Description:    Turn on the lights if somebody is standing there, turn off afterwards
---
    Rule:           Good night saver
    Description:    If a person sleeps, turn off his/her night-lamp
---
    Rule:           Bedroom Energy saver
    Description:    If nobody is in the room, turn off all lights
