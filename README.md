# Repurposing FC transceivers for ethernet

## Concept 
- The concept is possible. I was able to get full 10Gbe trow put over 8Gb FC transceiver [Avago AFBR-57D7APZ-E2](https://www.genuinemodules.com/image/catalog/pdf/1/AFBR-57D7APZ-E2.pdf) . The biggest issues is that basically all swítches rejects them. I found that MikroTik switches doesn't care about SFP+ pluggables. (now wondering what would happen if you plugged in 1.25Gbe SFP transceiver)

```mermaid
---
title: Diagram of testing case
---

graph LR;
    A([MikroTik-CRS354-48G-4S+2Q+RM])<-->B([8Gb FC-Avago AFBR-57D7APZ-E2]);
    B([8Gb FC-Avago AFBR-57D7APZ-E2])<-->|25M LC/LC fiber cable|C([8Gb FC-Avago AFBR-57D7APZ-E2]);
    C([8Gb FC-fill-in])<-->D([Intel X520 <br> Test bench]);
```

## Possible solutions - Untested
- First possible solution -> Cutting of the IC2 pins (pin 4 and 5) inside the transceiver and adding bare I2C 256bytes eeprom with ability to set the address to 0x50. With that you would be able to flash edit Module identification data so it can work in most of switches and gets initialized as 10GbE transceiver. (possibility to 5GbE or 2.5GbE) Disadvantage of this approach is losing the ability to read diagnostic data on 0x51 (not sure if the transceiver even when the 0x51 doesn't reply

- Second possible solution -> more cleaner and possible fully working is to create SFP+ middle man? A board with simple MCU that sits between switch and the transceiver. Passes trow all 0x51 communication while emulates the 256bytes with the correct parameters while telling the switch its 10Gbe transceiver. I believe this could be implemented in such a way that the MCU reads the transceivers eeprom and just substitutes the necessary parts while passes throw not deciding parameters. With that a plug and play device would be possible.
