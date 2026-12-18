# Repurposing FC transceivers for ethernet

The concept is possible. I was able to get full 10Gbe trow put over 8Gb FC transceiver () . The biggest issues is that basically all swítches rejects them. I found that MikroTik switches doesn't care about SFP+ plugables. (now wondering what would happen if you plugged in 1.25Gbe SFP transceiver)


Diagram of testing case
```mermaid
graph LR;
    MikroTik-XX([Database])<-->8Gb FC([Rectangle]);
    8Gb FC([Rectangle])-->25M LC/LC fiber cable([Start/End]);
    25M LC/LC fiber cable([Start/End])-->8Gb FC([Rectangle]);
    8Gb FC([Rectangle])-->Intel X520 + Test bench([Database]);
```
