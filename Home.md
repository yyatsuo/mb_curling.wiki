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
Prepare wires for the motor. QI connectors are recommended.
![IMG_0574](https://github.com/yyatsuo/mb_curling/assets/839778/2c7aac4b-818d-405a-80f5-b43858b49e08)

ダブルギアボックスのモータに配線を直接はんだづけする。
Soldering wire directly onto motors on the gearbox.
![IMG_0575](https://github.com/yyatsuo/mb_curling/assets/839778/544135fc-9c76-498b-ae41-8f9d0910c7df)

フロアを準備する。
Now prepare the floor part.
![IMG_0568](https://github.com/yyatsuo/mb_curling/assets/839778/f21f052f-f763-463c-9a01-0c1dc24b1051)

リアホイールにリアホイールアクスルを差し込み、3x16mmの皿キャップネジとM3ナットでフロアに取りつける。
Insert the rear axle into the rear wheel, then use a 3x16mm capped screw and an M3 nut to fix the wheel to the floor. 
![IMG_0569](https://github.com/yyatsuo/mb_curling/assets/839778/6d3d88ab-810d-46a8-a3a4-626d2471a120)

![IMG_0570](https://github.com/yyatsuo/mb_curling/assets/839778/1fcd1193-2c96-48e3-ac8d-4595110d2aaf)

マイクロスイッチのNOとNO、CとCを配線して、基板取りつけ用のQIコネクタと配線する。
Soldering NO-NO, C-C, of the micro switches, then attach QI connector.

![IMG_0577](https://github.com/yyatsuo/mb_curling/assets/839778/41b5dc95-ec10-4cae-98db-76a1124dc960)

マイクロスイッチにスイッチキャップを被せてフロアに取りつける。
Attach switch caps onto micro switches, and place them onto the floor.

ダブルギヤボックスを付属のネジとナットでフロアに取り付ける。
Attach the gearbox to the floor. Use screws and nuts contained in the gearbox kit.
![IMG_0578](https://github.com/yyatsuo/mb_curling/assets/839778/e6b95570-b6ef-4c05-a964-9f0d88247ed5)

左右バンパーをとりつける。
Place left and right bumper.
![IMG_0579](https://github.com/yyatsuo/mb_curling/assets/839778/605596a2-2901-4997-80d1-00b526625e82)

ボディを被せる。
Attach the body.
![IMG_0580](https://github.com/yyatsuo/mb_curling/assets/839778/82682362-0569-4e47-855b-6f6f6ee6a360)

ボディをM3のなべ小ネジとナットで固定する。
Secure the body with M3 screws and nuts.
![IMG_0581](https://github.com/yyatsuo/mb_curling/assets/839778/9d72e073-87a9-46c5-8fc0-263ed3b5cb76)

ボディ内側
Inside of the body.
![IMG_0582](https://github.com/yyatsuo/mb_curling/assets/839778/b3d8585f-8d8a-455c-a7d5-ded2026af82a)

ボディ外側
Outside of the body.
![IMG_0583](https://github.com/yyatsuo/mb_curling/assets/839778/83561044-55bf-4384-9e86-19686486d0c1)

基板のP0,P1,P2,3V,GNDのホールに12mmスペーサ（導電性のもの）をあらかじめとりつけておく。
Attach 12mm spacers (made of conductive materials) to P0, P1, P2, 3V, GND.
![IMG_0586](https://github.com/yyatsuo/mb_curling/assets/839778/bfaa0a52-f913-40c0-9ca0-f4c9a59ef2fd)

14mmのプラスペーサとプラネジで基板を蓋にとりつける。
Attach PCB board to the lid with 14mm spacers and screws.
![IMG_0588](https://github.com/yyatsuo/mb_curling/assets/839778/adec6fa6-f3e5-4b24-95de-8281b9ac5dd3)

トグルスイッチと006P電池スナップを配線して、蓋に取りつけ、基板と接続する。
Soldering toggle switch and 006P snap, connect with the PCB, and attach them to the lid.
![IMG_0584](https://github.com/yyatsuo/mb_curling/assets/839778/0819691c-ab2a-47e7-a01f-4b34699d4a15)

電池ホルダーとの距離に注意。
Make sure that the length of the wiring is long enough to reach the battery holder.
![IMG_0585](https://github.com/yyatsuo/mb_curling/assets/839778/54110712-182b-4ced-9a1e-afc17861bf98)

基板に左右のモータとスイッチ、電源のコネクタを接続する。
Connect all the wires to the PCB board.

モータの回転方向に注意する。
Check the rotate direction of the wheels are correct.

ボディに蓋を取り付ける
Attach the lid to the body.

![IMG_0593](https://github.com/yyatsuo/mb_curling/assets/839778/dfb44b63-d475-4906-a7ba-15732ae843d8)

micro:bitを取り付ける。
Attach micro:bit.

スチール性のなべ小ネジでも問題ないが隣接端子とのショートが気になる場合はプラネジを使うか、表面にナイロンワッシャーを挟むと良い。micro:bit裏面の隣接端子はダミーなのでショートしても問題ない。
If using screws made of conductive material, be careful not to touch the adjacent terminals.
Recommended to use nylon washers or plastic screws.
FYI the terminals on the backside of micro:bit are dummies, so there is no risk of short circuits.
![IMG_0594](https://github.com/yyatsuo/mb_curling/assets/839778/222dccf7-8a4c-4ed7-82d0-c7a4677a94cc)


# Programming Instruction

## モーターを駆動する
P0、P1端子に対してアナログで出力することでモーターを駆動できる。
P0端子で左側、P1端子で右側のモーターを駆動する。※左右どちらのモーターが動くかは接続次第
たとえばアナログ値1023だと5V、512だと2.5Vが出力される。アナログ値が小さすぎる場合、モーターが駆動しない場合がある。
R130モーターを駆動するには無負荷の状態でも最低1.5V必要。

## バンパーへの衝突を検知する
P2端子のアナログ値を読み取ることでバンパーが押されているかどうかを検知できる。（ハードウェアの設計ミスでデジタル値だと確実な動作を保証できない）
P2端子のアナログ値が310より小さい場合はバンパーが押された状態と判定する。
![image](https://github.com/yyatsuo/mb_curling/assets/839778/5819b6f6-0a2d-4dff-9f26-aa169777da23)

なお、ハードウェアの成約上、左右どちらのバンパーが押されたのかを区別することはできない。

## サンプルコード：バンパーへの衝突を検知したら1秒前進する
![image](https://github.com/yyatsuo/mb_curling/assets/839778/678873f0-49a5-4534-a9d4-c1508455a585)


