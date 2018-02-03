item name(en_US)      | name(ja_jp)     | recipe                                      | effect
----------------------|-----------------|---------------------------------------------|------------------
handaisymbol          | 阪大マーク       | handanium x7(u:3,m:3,b:1)                   | -
handanium             | ハンダニウム     | melt(handaniumore)                          | -
handaicredits         | 単位            | -                                           | -
handaidiploma         | 卒業証書        | -                                           | -
rice                  | 飯              | handaisymbol+wheat                          | 〇ウィザー
soba                  | 蕎麦            | handaisymbol+vines                          | 〇移動速度低下+移動速度向上lv5+跳躍lv5
udon                  | うどん          | handaisymbol+string                         | +耐性lv5
starchysauce          | あん            | handaisymbol+bonemeal                       | 〇吐き気
curry                 | カレー          | handaisymbol+netherwart                     | 〇弱体化+攻撃力上昇lv5
mapo                  | 麻婆            | handaisymbol+redstone                       | 〇マイナス効果->lv1
korokk                | コロッケ         | handaisymbol+potato                         | +体力増強
chickencutlet         | チキンカツ       | handaisymbol+rawchiken                      | 〇盲目+暗視
porkcutlet            | とんかつ         | handaisymbol+rawporkchop                    | +再生能力lv4

レシピで作成できる料理は、基本的に以下の効果が付与される

- 移動速度低下lv5
- 弱体化lv3
- ウィザーlv4
- 吐き気
- 盲目

ただし、料理はレシピ素材の効果を引き継ぐ。例えば、とんかつあんけうどんの場合、
とんかつ(+再生能力lv4)+あん(〇吐き気)+うどん(耐性lv5)により、最終的な効果はいかのようになる

- 移動速度低下lv5
- 弱体化lv3
- 再生能力lv4
- 耐性lv5
- ウィザーlv4
- 盲目

つまり、ウィザーlv4により、体力をtickごとに5ずつ減らされるが、再生能力lv4により6ずつ回復する。
移動は1/4の速度となり、周りが全く見えず、攻撃もほぼ与えられない。
ただし、耐性lv5によりほぼ敵のダメージを食らわない。

item name(en_US)      | name(ja_jp)     | recipe                                      | effect
----------------------|-----------------|---------------------------------------------|------------------
tenma                 | てんま          | rice+mapo+starchysauce+egg x5               | -
bigtenma              | てんま大        | rice x2+mapo+starchysauce+egg x5            | -
suprisingtenma        | びっくりてんま   | tenma x5                                     | -
shockingtenma        | どっきりてんま   | surprisingtenma x5                            | -
universaltenma       | うちゅうのてんま | shockingtenma x5                              | -
universaltenma       | うちゅうのてんま | shockingtenma x5                              | -
tianjincurrybowl     | 天津カレー       | rice+curry+egg x5                            | -
tianjinricebowl      | 天津飯           | rice+starchysauce+egg x5                     | -
bigtenma              | てんま大        | rice x2+mapo+starchysauce+egg x5            | -
tonkatuankakeudon    | とんかつあんかけうどん | udon + porkcutlet + starchysauce + egg | -
curryudon            | カレーうどん          | udon + curry                          | -
mapoudon             | 麻婆うどん            | udon + mapo                           | -
korokkudon           | コロッケうどん        | udon + korokk                         | -
currysoba            | カレーそば          | soba + curry                          | -
maposoba             | 麻婆そば            | soba + mapo                           | -
korokksoba           | コロッケそば        | soba + korokk                         | -
porkcutletcurry      | とんかつカレー      | curry + porkcutlet                    | -
chikencutletcurry    | チキンかつカレー    | curry + chikencutlet                   | -
mapocurry            | 麻婆カレー          | curry + mapo                           | -
korokkcurry          | コロッケカレー      | curry + korokk                         | -
porkcutletricebowl   | かつ丼             | rice + porkcutlet + egg                 | -
chikencutletricebowl | 親子丼              | rice + cooked chiken + egg             | -
