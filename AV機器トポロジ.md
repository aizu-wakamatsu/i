
```mermaid
flowchart LR
A[Panasonic DMR-BR100]
B[Panasonic DMR-BRT260]
C[STB]
D[Xbox One]
E[PlayStation]
TV[Panasonic TV-43W80B]
MSD[IDK MSD-501]
HDBT[HDBaseT Rx]
VP[HC3800]
AMP[HTX-35HDX]
A -- HDMI1 --> TV
B --> MSD
C --> MSD
MSD -- HDMI --> TV
MSD -- Cat5e --> HDBT
HDBT -- HDMI --> VP
```

