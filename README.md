# Repurposing FC transceivers for ethernet

The concept is possible. I was able to get full 10Gbe trow put over 8Gb FC transceiver () . The biggest issues is that basically all swítches rejects them. I found that MikroTik switches doesn't care about SFP+ plugables. (now wondering what would happen if you plugged in 1.25Gbe SFP transceiver)


Diagram of testing case

```mermaid
graph LR;
    A([MikroTik-XX])<-->B([8Gb FC-XX]);
    B([8Gb FC-XX])<-->|25M LC/LC fiber cable|C([8Gb FC]);
    C([8Gb FC-XX])<-->D([Intel X520 <br> Test bench]);
```

