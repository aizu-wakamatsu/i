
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
SW[HDMIセレクタ]
B -- HDMI1 --> TV
A -- HDMI2 --> AMP
C -- HDMI --> SW
D
E -- INPUT4 --> MSD
MSD -- HDMI1 --> AMP
AMP -- HDMI2 --> TV
MSD -- Cat5e --> HDBT
HDBT -- HDMI --> VP
SW -- HDMI3 --> TV
SW -- INPUT2 --> MSD
```

