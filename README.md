# Repurposing FC transceivers for ethernet

## Concept :
- The concept is possible. I was able to get full 10Gbe over 8Gb FC transceiver [Avago AFBR-57D7APZ-E2](https://www.genuinemodules.com/image/catalog/pdf/1/AFBR-57D7APZ-E2.pdf) . The biggest issues are that basically all swítches rejects them. I found that MikroTik switches doesn't care about SFP+ pluggables. (now wondering what would happen if you plugged in 1.25Gbe SFP transceiver) The issue with rejecting would be possible to fix by editing the eeprom inside the transceiver. The problem is that the I2C eeprom is inside the main MCU that is also responsible for coding and decoding the light signals and in my experience its most of them are either single write or write protected by password.  

```mermaid
---
title: Diagram of testing case
---

graph LR;
    A([MikroTik-CRS354-48G-4S+2Q+RM])<-->B([8Gb FC-Avago AFBR-57D7APZ-E2]);
    B([8Gb FC-Avago AFBR-57D7APZ-E2])<-->|25M LC/LC fiber cable|C([10GbE-fill-in]);
    C([10GbE-fill-in])<-->D([Intel X520 <br> Test bench]);
```

## Possible solutions - Untested :
- First possible solution -> Cutting of the IC2 pins (pin 4 and 5) inside the transceiver and adding bare I2C 256bytes eeprom with ability to set the address to 0x50. With that you would be able to flash edit Module identification data so it can work in most of switches and gets initialized as 10GbE transceiver. (possibility to 5GbE or 2.5GbE) Disadvantage of this approach is losing the ability to read diagnostic data on 0x51 (not sure if the transceiver initiates when the 0x51 doesn't reply)

- Second possible solution -> more cleaner and possible fully working is to create SFP+ interceptor. A board with simple MCU that sits between switch and the transceiver. Passes throw all 0x51 communication while emulates the 256bytes with the correct parameters while telling the switch its 10Gbe transceiver. I believe this could be implemented in such a way that the MCU reads the transceivers eeprom and just substitutes the necessary parts while passes throw not deciding parameters. With that a plug and play device would be possible.

- third possible solution -> some of the eeprom inside are write protected by password, there software that offers ability to brute force the password, so a brute forcing the passwaord would be another option.

-  fourth possible solution -> this is kinda based on luck I wasn't able to find one with standalone eeprom, but if you find one, you either can re-flash it immediately or you may need to disconnect write protection pin of the eeprom and then re-flashing it. From what I heard and researched most of 100mb and some 1.25gb have standalone eeprom or unprotected eeprom inside the main MCU.

## Software :

- For a editing and re-flashing the I personally used this https://github.com/bigbigmdm/SFP-Master. I personally used this fork for windows https://github.com/Anime4000/SFP-Master/releases.

## TO DO :
- [ ] SFP-Master has new version with new features for a scanning factory passwords. I want to look again into brute forcing etc - https://github.com/bigbigmdm/SFP-Master/releases/tag/v1.1.2
