# Repurposing FC transceivers for ethernet

## Concept 
The concept is possible. I was able to get full 10Gbe trow put over 8Gb FC transceiver [Avago AFBR-57D7APZ-E2](https://www.genuinemodules.com/image/catalog/pdf/1/AFBR-57D7APZ-E2.pdf) . The biggest issues is that basically all swítches rejects them. I found that MikroTik switches doesn't care about SFP+ plugables. (now wondering what would happen if you plugged in 1.25Gbe SFP transceiver)


Diagram of testing case
```mermaid
---
title: Diagram of testing case
---

graph LR;
    A([MikroTik-CRS354-48G-4S+2Q+RM])<-->B([8Gb FC-Avago AFBR-57D7APZ-E2]);
    B([8Gb FC-Avago AFBR-57D7APZ-E2])<-->|25M LC/LC fiber cable|C([8Gb FC-Avago AFBR-57D7APZ-E2]);
    C([8Gb FC-fill-in])<-->D([Intel X520 <br> Test bench]);
```

