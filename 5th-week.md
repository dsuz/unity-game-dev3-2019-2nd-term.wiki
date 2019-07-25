# 今日のテーマ

1. 3D Game Kit Lite を使う
2. Kit を使う過程で Unity の機能を学ぶ
3. 標準的なゲームの実装方法を学ぶ

# 3D Game Kit Lite をインポートする

以下の要領で 3D Game Kit Lite アセットをセットアップしたプロジェクトを作る。

1. 新しいプロジェクトを作る（設定は 3D にしておく）
2. Asset Store から [3D Game Kit Lite](https://assetstore.unity.com/packages/templates/tutorials/3d-game-kit-lite-135162) をプロジェクトにインポートする
3. ExampleScene シーンを開いて実行し、遊びながらどのような機能があるのかを確認する

# 検索

すばやく目的のオブジェクトやアセットを探すために、検索ボックスについておさらいする。

- 検索ボックスは Hierarchy ウィンドウと Project ウィンドウにある
  - ![image](https://user-images.githubusercontent.com/4126881/61892894-c8ec9f00-af47-11e9-813a-5023a81639df.png)
- 各検索ボックスではオブジェクト・アセットを名前の部分一致でインクリメンタルサーチすることができる
- 検索結果からオブジェクト・アセットを選択すると、それがどのパスにあるのかを知ることができる
- 検索結果からオブジェクト・アセットを選択して検索文字列を削除すると、検索結果はクリアされるが、それを選択した状態は維持される
- Hierarchy の検索ボックスにコンポーネント名を完全一致で入力すると、そのコンポーネントが追加されたオブジェクトを抽出できる
- ベースコンポーネントの名前で検索することもできる
  - Collider などで検索できる
- Project の検索では、検索ボックスの右にある Search by Type をクリックすると、アセットの種類ごとに検索することができる
  - ![image](https://user-images.githubusercontent.com/4126881/61892999-fa656a80-af47-11e9-89e3-1f7256be82cc.png)

## 参照

- [検索 - Unity マニュアル](https://docs.unity3d.com/ja/current/Manual/Searching.html)

# 地形を作り、毒の沼 (Acid pool) を作る

## 準備 (Probuilder, Polybrush)

以下の要領で、Probuilder で作ったモデルの表面に凹凸をつけるためのアセット Polybrush をセットアップする。

1. メニューから Edit > Project Settings... を選び、Player の設定から Scripting Runtime Version を .NET 4.0 に設定する
   - ![image](https://user-images.githubusercontent.com/4126881/61893193-752e8580-af48-11e9-9d98-0bb5e22011b0.png)
2. メニューから Window > Package Manager を選び Probuilder (Version 4 以上) をインストールする
   - Version 4 未満の場合は 4 以上に Update する
3. NewSceneCreato.cs の 60 行目でコンパイルエラーが出た場合はその行をコメントアウトする
4. [Asset Store から Polybrush](https://assetstore.unity.com/packages/tools/modeling/polybrush-beta-111427) をインポートする

## 地面を凹ませる

1. メニューから Kit Tools > Create New Scene... を選び、新しいシーンを作る
2. メニューから Tool > Polybrush > Polybrush Window を選び、Polybrush ウィンドウを表示する
3. Polybrush ウィンドウのツールから一番左の Push and pull vertex positions を選ぶ
   - ![image](https://user-images.githubusercontent.com/4126881/61893321-c474b600-af48-11e9-9211-1695bfa3b815.png)
   - この状態で Probuilder で作ったモデルの表面をドラッグする（小さい円を描くようにドラッグする）と、表面を盛り上げることができる
   - Crtrl + 左ドラッグすることで表面を凹ませることができる
   - 沼を作るので、ここでは凹ませる
   - Y 座標が -1.7 位になるとプレイヤーは死ぬ（仕様）ので、あまり凹ませすぎないこと
4. Plane を凹ませたら、メニューから Tool > Polybrush > Bake Vertex Streams を選んで Apply ボタンをクリックして、メッシュの変更を Collider に反映させる
   - ![image](https://user-images.githubusercontent.com/4126881/61893602-73b18d00-af49-11e9-9e37-d61416f9c382.png)
5. シーンを実行して、凹凸の通りに歩くことができることを確認する

## 毒の沼を作る

Acid という Prefab を凹みに合わせて設置し、落ちたら CheckPoint から再スタートすることを確認する

## 説明：CheckPoint について

Ellen を初期位置から動かす時は、必ず CheckPoint オブジェクトも一緒に動かして、CheckPoint のトリガーが Ellen に接触するようにしておくこと。

スタートした時に CheckPoint を通るようにしておかないと、プレイヤーがやられて再スタートする時に、CheckPoint を通っていないのでどこから再スタートしてよいかわからず、エラーになる。

## 説明：Polybrush について

Polybrush は Probuilder と組み合わせて動くが、Package Manager からインストールできる Polybrush 1.0.0 はどのバージョンの Probuilder とも一緒に動かなかった。まだバグがあるようなので注意する必要がある。

# 動く床 (Moving Platform) を設置する

1. MovingPlatform アセットをシーンに配置する
2. まずは実行してみる
   - このままでは動かない
3. MovingPlatform オブジェクトに追加されている Simple Translator コンポーネントの設定 Activate にチェックを入れると動き出す
   - ![image](https://user-images.githubusercontent.com/4126881/61893702-ae1b2a00-af49-11e9-9895-d092a347f150.png)
4. 実行を停止して、どこからどこまで動くかを設定する
   - Gizmo の [Start] [End] を移動させると、どこからどこに移動するかを設定することができる
   - 床の初期位置と [Start] [End] の場所は関係ない
   - Simple Translator コンポーネントの設定 Preview Position のスライダーを動かすと、どこからどこへ移動するかを実行しなくてもプレビューすることができる
5. その他、Simple Translator コンポーネントの主な設定は以下の通り
   - Loop Type
     - Once で一度だけ移動する
     - Ping Poing で往復する
     - Repeat で Start → End → Start → End を繰り返す
   - Accel Curve: easing を設定できる

# 床のスイッチ (Pressure Pad) を設置する

以下の要領で、Pressure Pad を設置し、踏んだら Moving Platform が動き出すように設定する。

1. 先ほど接地した MovingPlatform の Active を解除しておく
2. PressurePad プレハブを画面上に設置し、SendOnTriggerEnter コンポーネントを以下のように設定する
   - Interative Object に先ほど接地した MovingPlatform をアサインする
     - ![image](https://user-images.githubusercontent.com/4126881/61893890-21bd3700-af4a-11e9-885b-17fbf7d06759.png)
3. シーンを実行して PressurePad に乗り、MovingPlatform が動き出すことを確認する

# 課題

1. プロジェクト内に DoorSmall というプレハブがある。これをシーンに配置して、Pressure Pad を踏んだら<u>右（左）に開く</u>ように設定せよ。
   - DoorSmall に追加された Simple Translator の Interaction Type は Open であることに注意すること
2. Switch というプレハブがある。これをシーンに配置して、Switch に接触したら Moving Platform が動き出すように設定せよ。
