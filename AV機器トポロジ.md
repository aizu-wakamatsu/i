
```mermaid
flowchart LR
A["BD①(BR100)"]
B["BD②(BRT260)"]
C[STB]
D[Xbox]
E[PlayStation]
TV[テレビ]
MSD[マルチスイッチャ]
HDBT[HDBaseT Rx]
VP[プロジェクタ]
AMP[AVアンプ]
SW[HDMIセレクタ]
B -- HDMI1 --> TV
A -- HDMI2 --> AMP
C -- HDMI --> SW
D -- INPUT3 --> MSD
E -- INPUT4 --> MSD
MSD -- HDMI1 --> AMP
MSD -- LINE1 --> AMP
AMP -- HDMI2 --> TV
MSD -- Cat5e --> HDBT
HDBT -- HDMI --> VP
SW -- HDMI3 --> TV
SW -- INPUT2 --> MSD
```

