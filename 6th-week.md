# 今日のテーマ

1. 3D Game Kit Lite を使う
2. Kit を使う過程で Unity の機能を学ぶ
3. 標準的なゲームの実装方法を学ぶ

# メッセージを表示する

以下のようにして、画面にメッセージを表示したり、消したりできる。

1. DialogueCanvas プレハブを Hierarchy に配置する
2. InfoZone プレハブを Scene に配置する
   - そのままだと当たり判定の範囲が大きすぎるので Radius を小さくするとよい
   - 見えないオブジェクトなので、子オブジェクトを何か置くとよい
3. InfoZone の Interact On Trigger コンポーネントを以下のように設定する
   - ![image](https://user-images.githubusercontent.com/4126881/62299862-be368a80-b4b0-11e9-982f-7f18330b056c.png)
4. シーンを実行して InfoZone のトリガーに触れると、設定したテキストが表示されることを確認する
5. トリガーから出ると、テキストが消えることを確認する

# クリスタルの色を変える

以下の要領で、プロジェクト内で定義されている GameCommand を Send/Receive する。

1. Switch プレハブを Scene に配置する
2. Crystal プレハブを Scene に配置する
3. Switch プレハブを以下のように設定する
   - ![image](https://user-images.githubusercontent.com/4126881/62300267-6f3d2500-b4b1-11e9-9cff-bb3d481d634c.png)
4. 上記の設定をすることで、シーン上に Sender と Receiver の関係を示す Gizmo が描かれることを確認する
   - ![image](https://user-images.githubusercontent.com/4126881/62300420-b9bea180-b4b1-11e9-8e1a-1da348db524d.png)
   - この Gizmo は SendGameCommandEditor で描画している
5. また、Receiver に Sender の情報が追加されることを確認する
   - ![image](https://user-images.githubusercontent.com/4126881/62300668-29cd2780-b4b2-11e9-9e0d-c6cdae2181ef.png)
   - これは CommandReceiverEditor で操作されている
6. シーンを実行し、スイッチに触れたら Crystal の色が変わることを確認する

# 複数のスイッチを押したらドアを開く

Counter プレハブを使って、一定回数のコマンド送信が行われるとアクションを起こすように設定する。

1. DoorSmall プレハブを Scene に配置する
2. Counter プレハブを画面に配置する
   - Counter は見えないオブジェクトなので、ラベルを設定するとよい
   - ![image](https://user-images.githubusercontent.com/4126881/62302883-158b2980-b4b6-11e9-93bf-f8c92a67573f.png)
3. Switch プレハブを Scene に <u>３つ</u> 配置する
4. 以下のように、Switch オブジェクトの Send On Trigger コンポーネントを設定する
   - ![image](https://user-images.githubusercontent.com/4126881/62303195-a7933200-b4b6-11e9-89ca-587991ba2207.png)
5. Scene 上に配置した３つの Switch プレハブを元にしたオブジェクトを全て上のように設定する
6. 設定すると、以下のように Switch と Counter を関連付ける Gizmo が描かれることを確認する
   - ![image](https://user-images.githubusercontent.com/4126881/62303387-fccf4380-b4b6-11e9-90d8-141dc9c208f6.png)
7. Counter オブジェクトと DoorSmall オブジェクトを以下のように関連付ける
   - ![image](https://user-images.githubusercontent.com/4126881/62303568-5c2d5380-b4b7-11e9-95cb-ef364da0e2e0.png)
8. これで、以下のようにオブジェクト間の関連性が Gizmo として描かれる
   - ![image](https://user-images.githubusercontent.com/4126881/62303779-b3cbbf00-b4b7-11e9-991c-88a936a60cff.png)
9. シーンを実行して、３つすべての Switch に触れたらドアが開くことを確認する

## 課題

３つの Switch プレハブと MovingPlatform プレハブを Scene 上に置き、３つの Switch の内、任意の２つの Switch に触れたら MovingPlatform が動き出すように設定せよ。

また、その傍らに２つの Crystal プレハブを置き、任意の一つの Switch に触れると一つが点灯し、２つめの Switch に触れるともう一つも点灯するように設定せよ。

# 敵を配置する その１：Spitter

1. Spitter プレハブを Scene に配置する
2. Spitter Behaviour コンポーネントの Player Scanner を適当に設定し、索敵範囲を設定する
   - ![image](https://user-images.githubusercontent.com/4126881/62304431-e9bd7300-b4b8-11e9-9172-6c8cadb7fb1f.png)
   - View Blocker Layer Mask を使うと、「このレイヤーに所属しているオブジェクトの影に隠れると見つからない」ようにできる
3. シーンを実行し、Spitter の索敵範囲に入ると攻撃が始まり、攻撃に当たるとダメージを受けることを確認する

# 回復アイテムを置く

1. HealthCrate プレハブを Scene に配置する
2. HealthCrate オブジェクトの InteractOnTrigger コンポーネントを以下のように設定する
   - ![image](https://user-images.githubusercontent.com/4126881/62305082-305f9d00-b4ba-11e9-8511-c1952a387c80.png)
3. シーンを実行し、ダメージを受けてから HealthCrate に触れるとライフが回復することを確認する

# 敵を配置する その２：Chomper

1. Chomper プレハブを Scene に配置し、Chomper Behaviour の Player Scanner を適当に設定する
2. シーンを実行し、Chomper の索敵範囲に侵入すると挙動が変化することを確認する
   - ただし以下のエラーが Console に記録され、Chomper は近づいてこない
   - ```"SetDestination" can only be called on an active agent that has been placed on a NavMesh.```
3. Plane オブジェクト（地面となるオブジェクト）に NavMeshSurface コンポーネントを追加し、以下のように Agent Type を Chomper に変更して Bake ボタンを押す
   - ![image](https://user-images.githubusercontent.com/4126881/62305694-65b8ba80-b4bb-11e9-80d6-4fd7f42de39e.png)
   - これで Chomper 用の NavMesh が Bake される
4. 再びシーンを実行し、Chomper の索敵範囲に侵入すると追いかけてくることを確認する

# CheckPoint を配置する

1. Checkpoint プレハブを Scene に配置する
   - Collider のサイズが大きいので適宜調整する
   - ![image](https://user-images.githubusercontent.com/4126881/62306757-64888d00-b4bd-11e9-9540-dbab301a51a3.png)
2. シーンを実行し、以下を行うことで Checkpoint が機能していることを確認する
   1. Checkpoint に触れずに足場から飛び降りてスタート地点から再スタートする
   2. Checkpoint に触れてから足場から飛び降りると、Checkpoint から再スタートする

# シーン内をテレポートする

1. TransitionStart プレハブを<u>２つ</u> Scene に配置し、片方を TransitionEnd にリネームする
2. TransitionStart オブジェクトを以下のように設定する
   - ![image](https://user-images.githubusercontent.com/4126881/62309186-eda1c300-b4c1-11e9-8be7-ff7339c6af1a.png)

## 課題

これで実行しても TransitionStart から TransitionEnd へテレポートしない。3D Game Kit Lite には問題があり、この機能が期待通りに機能しない。どこに問題があるのかを突き止め、シーン内をテレポートするように修正せよ。

上記の問題を解決し、シーン内をテレポートできたら、別のシーンへ遷移するように設定せよ。プレハブは TransitionStart と TransitionDestination を使う。TransitionStart を以下のように設定し、それに応じて TransitionDestination を設定する。

![image](https://user-images.githubusercontent.com/4126881/62309801-21c9b380-b4c3-11e9-8a61-5ec81347a2fb.png)

# 参考

- [Unity Learn - Project - 3D Game Kit Lite](https://learn.unity.com/project/3d-game-kit-lite)

# 3D Game Kit について

Lite ではない 3D Game Kit については以下のページに解説がある。

- [Unity Learn - Project - 3D Game Kit](https://learn.unity.com/project/3d-game-kit)

3D Game Kit では岩をペイントするなど見た目の機能が充実しているが、処理が重く容量も大きい (2.2 GB) のでストレージ容量、スペック共に十分な PC で作業しましょう。