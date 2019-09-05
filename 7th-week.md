# 今日のテーマ

1. Creator Kit: RPG を使う
2. Kit を使う過程で Unity の機能を学ぶ
3. 標準的なゲームの実装方法を学ぶ

# プロジェクトを準備する

1. Unity 2019.1 以上をセットアップしておく
2. 2D のプロジェクトを新しく作る
3. Asset Store から [Creator Kit: RPG](https://assetstore.unity.com/packages/templates/tutorials/creator-kit-rpg-149309) をインポートする

# サンプルを実行する

1. Assets/Creator Kit - RPG/Scenes/SampleScene を実行して、以下のような操作を確認する
   - カーソルキー - 移動/選択
   - スペース - 選択確定

※）カーソルキーが移動と選択の両方の役割をしているところがポイントです

# 新しいシーンを作る

今回のプロジェクトでは BlankScene に必要なオブジェクトが構成されているので、BlankScene を duplicate してそのシーンを編集していく。

## PixelPerfectCamera の機能

1. Main Camera に追加されている PixelPerfectCamera コンポーネントの有効/無効を切り替えて機能を確認する
2. この機能は 2D Pixel Perfect パッケージに含まれる機能である
3. 2D Pixel Perfect パッケージ は Package Manager から追加できるが、Unity 2019 以降でないと追加できない

### 参照

- [2D Pixel Perfect：レトロな 8 ビットゲームの制作に向けた Unity プロジェクトのセットアップ方法](https://blogs.unity3d.com/jp/2019/03/13/2d-pixel-perfect-how-to-set-up-your-unity-project-for-retro-8-bits-games/)

# 家を作る

まず屋根なしの家を作り、次に屋根をつける。屋根は家に入ると透けるように作る。

1. Window > 2D > Tile Palette を使って家の屋根以外を作る

2. 一度再生して、家に入れることを確認する

3. HouseRoof プレハブをかぶせて屋根を塞ぐ

この状態では「屋根の下に入るとキャラクターが見えなくなる」状態である。これを「屋根を透けさせる」ことで、キャラクターの位置がわかるようにする。

## 屋根に透過を加える

1. HouseRoof のオブジェクトに Box Collider 2D を追加してトリガーに設定する
2. オブジェクトに Fadig Sprite コンポーネントを追加する

※）フェード（徐々に透ける）処理は FadingSpriteSystem コンポーネントが行っている

## 家にドアをつける

HouseOpenDoor プレハブを置く。このプレハブには特に機能はない。

# 参考

- [Tutorial - Creator Kit: RPG](https://learn.unity.com/project/5ccc189dedbc2a3ae01f0c0e)