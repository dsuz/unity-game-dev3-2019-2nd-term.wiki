# 今日のテーマ

1. 2D Game Kit を使う
2. Kit を使う過程で Unity の機能を学ぶ
3. 標準的なゲームの実装方法を学ぶ

# スイッチ (PressurePad) を踏んだらドアが開く

何かをすることで（イベントを起こすことで）ドアが開く、というギミックを作ることができる。

1. 次の２つのプレハブをシーンに配置する
   - /Assets/2DGamekit/Prefabs/Interactable/Door
   - /Assets/2DGamekit/Prefabs/Interactable/PressurePad
2. PressurePad と Door を以下のように関連付ける
   - ![image](https://user-images.githubusercontent.com/4126881/60671897-1cbb1980-9eaf-11e9-9ee4-12d4db8af27d.png)
3. シーンを実行して「スイッチを踏んだらドアが開く」ことを確認する

## 参照

- [イベントで扉を開く](https://unity3d.com/jp/learn/tutorials/projects/2d-game-kit/opening-door-events?playlist=50641)
- [Pressure Pad（感圧パッド）](https://unity3d.com/jp/learn/tutorials/projects/2d-game-kit/pressure-pad)

## ポイント

1. ドアを開けるのに、Animator.Play と State を指定していることに着目する

   - つまり、対象オブジェクトの Animator Controller を確認すると、ドアを閉じる State があり、それを指定すればドアを閉じることができる

2. PressurePad の以下の設定で、上に載っているものの数や重さでスイッチを入れることができる

   - Activation Type: Item Count/Item Mass - 上に載っているアイテムの数でスイッチが入るのか、重さで入るのか
   - Required Count/Mass - スイッチを入れるために必要なアイテムの数/重さ

3. トリガーとして /Assets/2DGamekit/Prefabs/Interactable/SingleUseSwitch, ReusableSwitch プレハブを以下のように設定して使うこともできる

   - ![image](https://user-images.githubusercontent.com/4126881/60672281-eb8f1900-9eaf-11e9-98a7-c1c5b84d2666.png)

   

# 敵を配置する

1. 敵は以下の２種類のプレハブがある
   - /Assets/2DGamekit/Prefabs/Enemies/Chomper
   - /Assets/2DGamekit/Prefabs/Enemies/Spitter
   - Chomper は体当たり攻撃 (Melee) を仕掛けてきて、Spitter は弾を吐いてくる (Ranged)
2. 以下のように Scanning settings で「索敵範囲」を指定することができる
   - ![image](https://user-images.githubusercontent.com/4126881/60675624-c0a8c300-9eb7-11e9-84d0-d83ad6119df3.png)

## 参照

- [敵](https://unity3d.com/jp/learn/tutorials/projects/2d-game-kit/enemies)
- [Enemy Behaviour（敵の挙動）](https://unity3d.com/jp/learn/tutorials/projects/2d-game-kit/enemy-behaviour)

## ポイント

- Spitter は動かない
- Chomper は動いていて、近づくと体当たりしてくる
- 敵のプレハブには、子オブジェクトに SFX をコントロールする機能がある
- /Assets/2DGamekit/Prefabs/Enemies/EnemySpawner プレハブで敵を spawn させることができる

# ダメージを与える

Damager コンポーネントを追加したオブジェクトは、Damagable コンポーネントを追加したオブジェクトにダメージを与えることができる。

1. 敵 (Spitter) を配置して、その上に /Assets/2DGamekit/Prefabs/Interactable/PushableBox プレハブを配置する
2. PushableBox オブジェクトに Damager コンポーネントを追加し、以下のようにして「敵に当たるように」設定し、当たり判定の範囲を設定する
   - ![image](https://user-images.githubusercontent.com/4126881/60680368-010f3d80-9ec6-11e9-87f8-956c210a5d48.png)
3. シーンを実行して PushableBox が敵の上に落ちて敵を倒すことを確認できれば OK です

## 参照

- [オブジェクトを使ってダメージを与える](https://unity3d.com/jp/learn/tutorials/projects/2d-game-kit/damaging-objects?playlist=50641)
- [ダメージシステム](https://unity3d.com/jp/learn/tutorials/projects/2d-game-kit/damage-system)

## ポイント

1. Damager > Damagable の関係を使うと次のようなことができる
   - Spike プレハブに敵を触れさせて倒す
   - 任意のオブジェクトを敵に当てて倒す
   - 敵に任意のオブジェクトを破壊させる

# その他のプレハブの説明

1. /Assets/2DGamekit/Prefabs/Audio/BackgroundMusicPlayer
   - BGM を鳴らす
2. /Assets/2DGamekit/Prefabs/Interactable/ 以下のプレハブ
   1. Bridge - 単なる足場
   2. DestructableColumn - 破壊できる柱
   3. DestructableWall - 破壊できる大岩
   4. HealthPickup - 体力回復アイテム
   5. PassThroughPlatform/PassThroughPlatformLong - 下から通り抜けられる足場

# 参考

- [2D Game Kit チュートリアル（日本語）](https://unity3d.com/jp/learn/tutorials/s/2d-game-kit)
- [Video: 2D Game Kit Walkthrough（日本語字幕付き動画）](https://learn.unity.com/tutorial/video-2d-game-kit-walkthrough?projectId=5c51481eedbc2a00206944f0#)
- [2D Game Kit はじめの一歩：ジャンプゲームを作ってみよう](https://am1.jp/tutorials/unity/jump-game/)
- [Unity 2D Game Kitの基本的な使い方](https://qiita.com/squall22446688/items/caec9d2d7d72ae6522ef)
- [2D Game Kitで2Dの勉強](http://bibinbaleo.hatenablog.com/entry/2018/02/20/195454)
- [2D Game Kitでキャラクターの絵を差し替える際のポイント](http://tsubakit1.hateblo.jp/entry/2018/04/14/233426)