# 今日のテーマ

1. 2D Game Kit を使う
2. Kit を使う過程で Unity の機能を学ぶ
3. 標準的なゲームの実装方法を学ぶ
4. Asset Bundle の基本的な使い方を学ぶ

# シーン間を移動する

1. 新しいシーンを（もうひとつ）作る
2. /Assets/2DGamekit/Prefabs/Interactables/Teleporter プレハブをシーンに配置し、次のように設定する
   - ![image](https://user-images.githubusercontent.com/4126881/61068230-7c339f00-a444-11e9-9150-f136bb3b27d0.png)
3. 移動先のシーンの移動先にしたい地点に /Assets/2DGamekit/Prefabs/SceneControl/TransitionDestination プレハブを配置し、以下のように設定する
   - ![image](https://user-images.githubusercontent.com/4126881/61068384-db91af00-a444-11e9-9788-95baf98683dd.png)
4. シーンを実行し、Teleporter に入ったらシーンのロード画面が表示され、TransitionDestination にキャラクターが移動することを確認する

## その他

どこからどこへ移動するかはタグでペアを指定する。任意の GameObject を移動させられるが、シーン間移動はプレイヤー以外のオブジェクトは移動させられない。

移動元は、/Assets/2DGamekit/Prefabs/SceneControl/TransitionStart プレハブでもよい。これは移動元となるもっとも基本的なプレハブとなる。



# メッセージを表示する

イベント発生時にメッセージを表示する。

1. /Assets/2DGamekit/Prefabs/UIPrefabs/DialogueCanvas プレハブをシーンに配置する
   - 名前で想像できる通り、メッセージを表示するための Canvas である
2. /Assets/2DGamekit/Prefabs/Interactables/InfoPost プレハブをシーンに配置する
   - 触ったら情報が表示される（ような形の）オブジェクト
3. InfoPost を以下のように設定する
   - ![image](https://user-images.githubusercontent.com/4126881/61064412-ae410300-a43c-11e9-9e67-5ce11ddc4105.png)
4. シーンを実行し、InfoPost に触れるとメッセージが表示されることを確認する

## その他

ActivateCanvasWithText のパラメーターに日本語を指定すると適切に表示されない。これは TextMesh Pro を使っているからで、TextMesh Pro で日本語を表示するためには以下のようにしてフォント アトラスを作る必要がある。

1. [UnityのText Mesh Proでほぼ全ての日本語を表示させる](https://qiita.com/kgsi/items/08a1c78b3bee71136156)
2. [UnityのTextMeshProを日本語で使えるようにする方法](https://qiita.com/squall22446688/items/0af50b957aca8a4b3881)

メッセージを表示するイベントは InfoPost でなくてもよい。例えば PressurePad でもよい。InfoPost は 2D の Trigger と InteractOnButton2D を組み合わせているので、この組み合わせさえあれば他はなんでもよい。

# Asset Bundle を使う

サンプル パッケージを使って Asset Bundle の基本的な使い方を学ぶ。

1. [AssetBundle.unitypackage](https://github.com/dsuz/unity-game-dev3-2019-2nd-term/raw/master/UnityPackages/AssetBundle.unitypackage) をダウンロードしてプロジェクトにインポートする
   - 新しいプロジェクトを作り、そこにインポートした方がよいでしょう
   - この unitypackage は Unity 2018 以降で動きます
2. 使い方は以下の通り
   1. Download Asset Bundle ボタンを押すと、指定した URL からアセットバンドルをダウンロードする。ダウンロード済みの場合はローカルのキャッシュを使う。アセットバンドルの URL の指定は AssetBundleManager オブジェクトを選んで Inspector から設定する。
   2. Use Asset ボタンを押すと、アセットバンドルから、指定した名前のアセットをロードして Instantiate する。アセット名は AssetBundleManager オブジェクトを選んで Inspector から設定する。
   3. Delete Cache ボタンを押すと、アセットバンドルのキャッシュを削除する
3. 以下のことをやってみる
   1. アプリケーションをビルドして、動作を確認する。
   2. メニューの Tools から AssetBundle をビルドできる。ここで、Prefabs 以下の AssetBundle の名前を入れ替えてビルドする。
   3. 名前を入れ替えてビルドした AssetBundle を Web サーバーにアップロードする。
   4. アプリを起動してアセットバンドルをダウンロードし、アセットを Instantiate すると、生成されるオブジェクトが変わる。

## 説明

![image](https://user-images.githubusercontent.com/4126881/61059632-44246000-a434-11e9-8212-85a04781069b.png)

## 参考

- [アプリに含めるアセットを抑えて、アプリサイズを小さくする](http://tsubakit1.hateblo.jp/entry/2016/08/18/230707)
- [AssetBundleのキャッシュを完全に理解する](https://qiita.com/k7a/items/23d909ffeea3bab7dfcb)

# アイテムを集めると開く扉を作る

1. /Assets/2DGamekit/Prefabs/Interactables/Key プレハブをシーンに３つ配置し、以下の変更を加える

   1. それぞれ Key1, Key2, Key3 に名前を変える
   2. ３つのオブジェクトに Inventory Item コンポーネントを追加し、Layers に Player を設定する
   3. ３つのオブジェクトの Disable On Enter にチェックを入れる
   4. ３つのオブジェクトの Collider の大きさを調整する
   5. それぞれの Inventory Key に Key1, Key2, Key3 と設定する
   6. 全て設定すると以下のようになる
      - ![image](https://user-images.githubusercontent.com/4126881/61070231-1eee1c80-a449-11e9-88c3-bb84c9d200a4.png)

2. /Assets/2DGamekit/Prefabs/Interactables/Door プレハブをシーンに配置する

3. Door に Hub Door コンポーネントを追加し、以下のように設定する

   - ![image](https://user-images.githubusercontent.com/4126881/61070351-6d032000-a449-11e9-9d39-b1a1da58d976.png)

4. HubDoor.cs の 34~35 行目の以下の部分をコメントアウトする

   - ```csharp
     keyDirectorTrigger.OverrideAlreadyTriggered (true);
     m_SpriteRenderer.sprite = unlockStateSprites[stateIndex];
     ```

5. 実行して３つのキーを取るとドアが開くことを確認する

## その他

コメントアウトを行った理由は以下の通り。

1. KeyDirectorTrigger はリファレンスによると「設定しなくてもよい」はずなのだが、このコードだと設定しないと NRE が発生するため
2. UnlockStateSprites を設定して「キーを取るごとに表示が変わる」ように設定すれば２行目はコメントアウトしなくてもよい

上記の設定は、アイテムに Inventory Item コンポーネントを追加することにより、Inventory Controller（プレイヤー Ellen に追加済み）で持ち物として管理することができる。Hub Door に設定したキーのアイテムが全て Inventory に追加されると、Unlock されて OnUnlocked イベントが発生する。

## 参考

- [インベントリシステム](https://unity3d.com/jp/learn/tutorials/projects/2d-game-kit/inventory-system?playlist=50641)
- [HubDoor（条件を満たすと開く扉）](https://unity3d.com/jp/learn/tutorials/projects/2d-game-kit/hubdoor?playlist=50641)

# 参考

- [2D Game Kit チュートリアル（日本語）](https://unity3d.com/jp/learn/tutorials/s/2d-game-kit)
- [Video: 2D Game Kit Walkthrough（日本語字幕付き動画）](https://learn.unity.com/tutorial/video-2d-game-kit-walkthrough?projectId=5c51481eedbc2a00206944f0#)
- [2D Game Kit はじめの一歩：ジャンプゲームを作ってみよう](https://am1.jp/tutorials/unity/jump-game/)
- [Unity 2D Game Kitの基本的な使い方](https://qiita.com/squall22446688/items/caec9d2d7d72ae6522ef)
- [2D Game Kitで2Dの勉強](http://bibinbaleo.hatenablog.com/entry/2018/02/20/195454)
- [2D Game Kitでキャラクターの絵を差し替える際のポイント](http://tsubakit1.hateblo.jp/entry/2018/04/14/233426)