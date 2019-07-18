# 今日のテーマ

1. 2D Game Kit を使う
2. Kit を使う過程で Unity の機能を学ぶ
3. 標準的なゲームの実装方法を学ぶ
4. 3D Game Kit Lite をセットアップする

# Inventory その２ - アイテムを拾って武器を使えるようにする

プレイヤーの武器を使えない状態にしておき、アイテムを取ったら武器が使えるようにする。

1. メニューから Kit Tools > Create New Scene を選んで新しくシーンを作る
   - 必ずしも新しいシーンで作業しなくてもよいが、設定を間違えて以前のシーンが期待通りに動かなくなる事を防ぐなら新しいシーンを作った方がよい
2. 適当に足場を作る
   - 足場には PassThroughPlatform, PassThroughPlatformLong というプレハブが使える
   - メニューから Window > 2D > Tile Palette を選んでタイルパレットを並べてもよい
3. 以下のようにして、プレイヤー（Ellen オブジェクト）が武器を持たないように設定する
   - ![image](https://user-images.githubusercontent.com/4126881/61460194-36795800-a9a9-11e9-8356-428a937bc58f.png)
4. シーンを実行して、O / K キーを押しても攻撃が出ないことを確認する
5. アイテムとして、適当なスプライトを（２つ）シーン上に配置する
   - KeySpin ~~~ というスプライトがあるのでそれを使うとよいでしょう。銃やこん棒を表す都合のよいスプライトはキットに含まれていませんでした。
6. 配置したアイテムをそれぞれ以下のように設定する
   - ![image](https://user-images.githubusercontent.com/4126881/61461289-60cc1500-a9ab-11e9-9374-e15907edddf0.png)
   - ![image](https://user-images.githubusercontent.com/4126881/61461290-6164ab80-a9ab-11e9-9a14-5c9a0890fb3d.png)
7. シーンを実行し、Staff を取ると Melee Attack が、Gun を取ると Ranged Attack ができるようになることを確認する

## 説明

これは 2D Game Kit の Inventory System により実現している。Ellen のプレハブにはあらかじめ Inventory Controller コンポーネントが追加されており、Key = Staff のアイテムを取った時には PlayerInput.EnableMeleeAttacking が呼ばれるように設定されている。同様に Key = Gun のアイテムを取ると PlayerInput.EnableRangedAttacking が呼ばれるように設定されている。

![image](https://user-images.githubusercontent.com/4126881/61462236-41ce8280-a9ad-11e9-8520-aaa48e5fa5e5.png)

## 課題

前述の Inventory Controller を見ると、On Remove で武器を使えなくするように設定されている。ただし「インベントリから武器を削除するコンポーネント」は Kit 内にない。「インベントリからアイテムを削除する」コンポーネントを作り、それをシーン上で「武器が使えなくなるギミック」として動くように構成せよ。

- 例: 「取ると武器が使えなくなるアイテム」を作る
- 例: 「侵入すると武器が使えなくなるエリア」を作る

### ヒント

1. InventoryItem.OnTriggerEnter2D() で InventoryController.AddItem() を呼んでいる
2. InventoryController クラスを調べると、RemoveItem() という関数がある
3. （InventoryController.RemoveItem() を呼んでいるコードはプロジェクト内にない）

## 参考

- [インベントリシステムの利用](https://unity3d.com/jp/learn/tutorials/projects/2d-game-kit/using-inventory-system?playlist=50641)
- [インベントリシステム](https://unity3d.com/jp/learn/tutorials/projects/2d-game-kit/inventory-system?playlist=50641)

# Director Trigger を使って Timeline を再生する

トリガーに接触したら Timeline を再生する仕組みを作る。手順としては大まかに分けて「再生するための Timeline を作る」と「Director Trigger を使って Timeline の再生を開始する」になる。以下にその手順を示す。

1. 新たに Canvas を作り (GameObject > UI > Canvas)、その下に TextMeshPro Text (GameObject > UI > TextMeshPro Text) を次のように配置する
   - ![image](https://user-images.githubusercontent.com/4126881/61473718-ef4b9100-a9c1-11e9-9801-acc7f14225fa.png)
2. 新しく Timeline アセットを作る（メニューから Assets > Create > Timeline を選ぶ）
3. TextMeshPro Text オブジェクトに Playable Director コンポーネントを追加して、以下のように設定する
   - ![image](https://user-images.githubusercontent.com/4126881/61475131-16f02880-a9c5-11e9-9ba9-f81cbeb8664e.png)
4. Hierarchy から TextMeshPro Text オブジェクトを選んだ状態で、メニューから Window > Sequencing > Timeline を選んで Timeline ウインドウを表示する
   - これでオブジェクトに関連付けられた Timeline を編集できる
5. Timeline ウィンドウで Add > Gamekit2D > Scrolling Text Track を選び、トラックを追加する
6. トラックの編集対象である Text Mesh Pro UGUI に TextMeshPro Text オブジェクトを割り当てる
7. トラックの右端にある ▼三 というマークをクリックして Add Scrolling Text Clip を選んで Clip を追加する
8. Scrolling Text Clip を設定し、最終的に以下のような状態にする
   - ![image](https://user-images.githubusercontent.com/4126881/61474932-9fba9480-a9c4-11e9-91d0-ea0bd4390dd0.png)
9. プレビュー再生ボタンをクリックして文字が流れることを確認する
10. シーンを実行して文字が流れることを確認する（これは Play On Awake にしているため）
11. TextMeshPro Text オブジェクトに追加した Playable Director の Play On Awake を外し、シーンを実行するだけでは再生されないように設定する
12. 接触したら Timeline を再生するポイントを作るために、空の GameObject を作る
    - プレイヤーが接触できる場所に設定すること
13. Director Trigger コンポーネントを追加する
    - エラーメッセージを確認する
    - これは RequiredComponent を使うことで制御されている
    - ベースコンポーネントを指定した時と、実際に使えるコンポーネントを指定した時で挙動が変わる
14. GameObject に Trigger と Director Trigger コンポーネントを追加し、以下のように設定する
    - ![image](https://user-images.githubusercontent.com/4126881/61476010-0a6ccf80-a9c7-11e9-8059-925c79cbeab4.png)
15. シーンを実行し、プレイヤーがトリガーに侵入すると文字が流れることを確認する

# 説明

1. トリガー → Director Trigger → Playable Director → Timeline という流れで処理されて Timeline の再生が行われる
2. Director Trigger の設定により以下のような設定ができる
   - 何がトリガーに入ったら Timeline が再生されるか (Triggering Game Object)
   - 再生は一度だけか、毎回か (Trigger Type: Once / Everytime)

# 参考

- [2D Game Kit チュートリアル（日本語）](https://unity3d.com/jp/learn/tutorials/s/2d-game-kit)
- [Video: 2D Game Kit Walkthrough（日本語字幕付き動画）](https://learn.unity.com/tutorial/video-2d-game-kit-walkthrough?projectId=5c51481eedbc2a00206944f0#)
- [2D Game Kit はじめの一歩：ジャンプゲームを作ってみよう](https://am1.jp/tutorials/unity/jump-game/)
- [Unity 2D Game Kitの基本的な使い方](https://qiita.com/squall22446688/items/caec9d2d7d72ae6522ef)
- [2D Game Kitで2Dの勉強](http://bibinbaleo.hatenablog.com/entry/2018/02/20/195454)
- [2D Game Kitでキャラクターの絵を差し替える際のポイント](http://tsubakit1.hateblo.jp/entry/2018/04/14/233426)

# 3D Game Kit Lite をインポートする

来週以降の準備のために、以下の要領で 3D Game Kit Lite アセットをセットアップしたプロジェクトを作る。

1. 新しいプロジェクトを作る（設定は 3D にしておく）
2. Asset Store から [3D Game Kit Lite](https://assetstore.unity.com/packages/templates/tutorials/3d-game-kit-lite-135162) をプロジェクトにインポートする
3. ExampleScene シーンを開いて実行し、遊びながらどのような機能があるのかを確認する