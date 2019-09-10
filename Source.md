This is being based on [this Polygon post](https://www.polygon.com/videos/2019/9/9/20849172/unraveled-how-to-calculate-pet-hp-hit-points) and the [accompanying video](https://www.youtube.com/watch?v=9Jcxc-ddWKI).

Formula: `HP = b + (u * m)`

![Data Sheet](https://cdn.vox-cdn.com/uploads/chorus_asset/file/19167688/HP_Behavior_Data_Sheet.png)

| TYPE | DOG | CAT | FISH | REPTILE | BIRD | EQUINE | SMALL MAMMAL | BUG | AMPHIBIAN | FARM ANIMAL | EXOTIC | PLANT |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MODIFICATION (m) | 2.4 | 2 | 3.1 | 2.8 | 2.3 | 2.4 | 2.4 | 2.3 | 2.2 | 2.2 | 2.8 | 2.2 |
| ROGUE BASE (b) | 35 | 40 | 20 | 30 | 40 | 45 | 10 | 1 | 40 | 50 | 35 | 30 |
| CLERIC BASE (b) | 76 | 75 | 73 | 78 | 79 | 86 | 51 | 40 | 77 | 88 | 83 | 68 |
| PALADIN BASE (b) | 116 | 110 | 126 | 126 | 116 | 126 | 91 | 77 | 114 | 126 | 130 | 106 |
| RANGER BASE (b) | 156 | 144 | 178 | 173 | 154 | 166 | 131 | 115 | 150 | 163 | 177 | 143 |
| BARBARIAN BASE (b) | 196 | 179 | 231 | 221 | 191 | 206 | 171 | 152 | 187 | 201 | 224 | 181 |