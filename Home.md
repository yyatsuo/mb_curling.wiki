Welcome to the mb_curling wiki!

# About
mb_curling is a small project to build a curling robot using BBC micro:bit.
I started this project for an event organized by volunteers at a cyber university.
This robot is greatly inspired by the curling robot developed by Switch Education.
The cost for one curling robot is about 1,500 JPY. You need 6 to 10 stones to play a curling game.

mb_curlingはmicro:bitを使ったカーリングロボットを製作するプロジェクトです。
有志が企画したサイバー大学e運動会のために立ち上がりました。
カーリングロボットの製作にあたってはSwitch Educationが販売しているカーリングロボットを参考にしています。
カーリングストーン１個の製作費用は1500円程度が目安です。カーリング競技を行う場合、6個～10個程度必要になります。

# Bill of Materials

| Part | Description | Qty |
| ---- | ---- | ---- |
| L293D DIP 16-Pin | Motor Driver | 1 |
| NJU7223F33 | TO-220F 3.3V Regulator | 1 |
| NJM2396F50 | TO-220F 5.0V Regulator | 1 |
| 22μF Capacitor | Aluminum Electrolytic Capacitor | 1 |
| 0.1μF Capacitor | Ceramic Capacitor | 1 |
| 0.3μF Capacitor | Ceramic Capacitor | 1 |
| 10kΩ Resistor | Either carbon film or metal film | 1 |
| Tamiya Double Gear Box | Educational Construction Series No.168 | 1 |
| Micro Switch | For rear bumper | 2 |
| Toggle Switch | For power switch | 1 |
| M3x16mm Hex socket head cap screw | For rear wheel axel | 1 |
| M3 brass nut | | 8 |
| M3x7mm nylon screw | | 9 |
| M3x16mm nylon hex spacer | Threaded Male-Female | 2 |
| M3x10mm brass hex spacer | Threaded Male-Female | 5 |
| Rubber band size #16 | for front tyre | 2 |
| Floor | 3d-printed parts| 1 |
| Bumper (R) | 3d-printed parts | 1 |
| Bumper (L) | 3d-printed parts | 1 |
| Body | 3d-printed parts | 1 |
| Lid | 3d-printed parts | 1 |
| Front Wheel | 3d-printed parts | 2 |
| Rear Wheel | 3d-printed parts | 1 |
| Rear Wheel Axel | 3d-printed parts | 1 |
| Microswitch Cover | 3d-printed parts | 2 |

# Build Instruction
TODO
- [ ] Add English version
- [ ] Resize photos

モータ用の配線を準備する。基板側の接続用にはQIコネクタを使用すると良い。
![IMG_0574](https://github.com/yyatsuo/mb_curling/assets/839778/2c7aac4b-818d-405a-80f5-b43858b49e08)

ダブルギアボックスのモータに配線を直接はんだづけする。
![IMG_0575](https://github.com/yyatsuo/mb_curling/assets/839778/544135fc-9c76-498b-ae41-8f9d0910c7df)

フロアを準備する。
![IMG_0568](https://github.com/yyatsuo/mb_curling/assets/839778/f21f052f-f763-463c-9a01-0c1dc24b1051)

リアホイールにリアホイールアクスルを差し込み、3x16mmの皿キャップネジとM3ナットでフロアに取りつける。
![IMG_0569](https://github.com/yyatsuo/mb_curling/assets/839778/6d3d88ab-810d-46a8-a3a4-626d2471a120)

![IMG_0570](https://github.com/yyatsuo/mb_curling/assets/839778/1fcd1193-2c96-48e3-ac8d-4595110d2aaf)

マイクロスイッチのNOとNO、CとCを配線して、基板取りつけ用のQIコネクタと配線する。
TODO: ここに簡易配線図を追加
![IMG_0577](https://github.com/yyatsuo/mb_curling/assets/839778/41b5dc95-ec10-4cae-98db-76a1124dc960)

マイクロスイッチにスイッチキャップを被せてフロアに取りつける。
ダブルギヤボックスを付属のネジとナットでフロアに取り付ける。
![IMG_0578](https://github.com/yyatsuo/mb_curling/assets/839778/e6b95570-b6ef-4c05-a964-9f0d88247ed5)

左右バンパーをとりつける。
![IMG_0579](https://github.com/yyatsuo/mb_curling/assets/839778/605596a2-2901-4997-80d1-00b526625e82)

ボディを被せる。
![IMG_0580](https://github.com/yyatsuo/mb_curling/assets/839778/82682362-0569-4e47-855b-6f6f6ee6a360)

ボディをM3のなべ小ネジとナットで固定する。
![IMG_0581](https://github.com/yyatsuo/mb_curling/assets/839778/9d72e073-87a9-46c5-8fc0-263ed3b5cb76)

ボディ内側
![IMG_0582](https://github.com/yyatsuo/mb_curling/assets/839778/b3d8585f-8d8a-455c-a7d5-ded2026af82a)

ボディ外側
![IMG_0583](https://github.com/yyatsuo/mb_curling/assets/839778/83561044-55bf-4384-9e86-19686486d0c1)

基板のP0,P1,P2,3V,GNDのホールに12mmスペーサ（導電性のもの）をあらかじめとりつけておく。
![IMG_0586](https://github.com/yyatsuo/mb_curling/assets/839778/bfaa0a52-f913-40c0-9ca0-f4c9a59ef2fd)

14mmのプラスペーサとプラネジで基板を蓋にとりつける。
![IMG_0588](https://github.com/yyatsuo/mb_curling/assets/839778/adec6fa6-f3e5-4b24-95de-8281b9ac5dd3)

トグルスイッチと006P電池スナップを配線して、蓋に取りつけ、基板と接続する。
![IMG_0584](https://github.com/yyatsuo/mb_curling/assets/839778/0819691c-ab2a-47e7-a01f-4b34699d4a15)

電池ホルダーとの距離に注意。
![IMG_0585](https://github.com/yyatsuo/mb_curling/assets/839778/54110712-182b-4ced-9a1e-afc17861bf98)

基板に左右のモータとスイッチ、電源のコネクタを接続する。
モータの回転方向に注意する。

TODO:ここに写真を追加

ボディに蓋を取り付ける
![IMG_0593](https://github.com/yyatsuo/mb_curling/assets/839778/dfb44b63-d475-4906-a7ba-15732ae843d8)

micro:bitを取り付ける。
スチール性のなべ小ネジでも問題ないが隣接端子とのショートが気になる場合はプラネジを使うか、表面にナイロンワッシャーを挟むと良い。micro:bit裏面の隣接端子はダミーなのでショートしても問題ない。
![IMG_0594](https://github.com/yyatsuo/mb_curling/assets/839778/222dccf7-8a4c-4ed7-82d0-c7a4677a94cc)


# Programming Instruction
T.B.D