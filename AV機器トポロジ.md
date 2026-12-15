
```mermaid
flowchart LR
A["BD①(BR100)"]
B["BD②(BRT260)"]
C[STB]
D[Xbox]
E[PlayStation]
F[前面入力]
ANT[メディアコンセント]
GW[NWゲートウェイ]
HUB[L2SW]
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
F -- INPUT1 --> MSD
MSD -- HDMI1 --> AMP
AMP -- HDMI2 --> TV
MSD -- HDBaseT INPUT --> HDBT
HDBT -- HDMI --> VP
SW -- HDMI3 --> TV
SW -- INPUT2 --> MSD

MSD -- INPUT9/10 --> ミキサ
ミキサ -- LINE1 --> AMP

ANT -- アンテナ線 --> C
C -- アンテナ線 --> B
B -- アンテナ線 --> A
A -- アンテナ線 --> TV

ANT -- WAN --> GW
GW -- LAN --> HUB
HUB -- LAN --> TV
HUB -- LAN --> MSD
HUB -- LAN --> B
HUB -- LAN --> C
HUB -- LAN --> D
```


```mermaid
flowchart LR
A["BD①(BR100)"]
B["BD②(BRT260)"]
C[STB]
D[Xbox]
E[PlayStation]
F[前面入力]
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
F -- INPUT1 --> MSD
MSD -- HDMI1 --> AMP
AMP -- HDMI2 --> TV
MSD -- HDBaseT INPUT --> HDBT
HDBT -- HDMI --> VP
SW -- HDMI3 --> TV
SW -- INPUT2 --> MSD
```

```mermaid
flowchart LR
A["BD①(BR100)"]
B["BD②(BRT260)"]
C[STB]
D[Xbox]
E[PlayStation]
F[前面入力]
TV[テレビ]
MSD[マルチスイッチャ]
HDBT[HDBaseT Rx]
VP[プロジェクタ]
AMP[AVアンプ]
SW[HDMIセレクタ]
B -- HDMI1 --> TV
A -- HDMI2 --> AMP
C -- HDMI --> SW
D -- INPUT3 --> AMP
E -- INPUT4 --> MSD
F -- INPUT1 --> AMP
MSD -- HDMI1 --> AMP
AMP -- HDMI2 --> TV
MSD -- HDBaseT INPUT --> HDBT
HDBT -- HDMI --> VP
SW -- HDMI3 --> TV
SW -- INPUT2 --> AMP
```

