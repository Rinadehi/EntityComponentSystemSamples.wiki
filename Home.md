# Unity ECS sample "Boids" with EyeTracker Support

Unity公式によるECSのサンプル、"BoidExample"に対してTobii Eye Trackerの視線入力を受け付けるよう改変を加えました。

サンプルには魚群と魚群が避けていくサメが存在しています。このサメはアニメータによって動きが設定されていますが、これをアイトラッカーの視線の先にくるように変更することで、視線の先の魚達が避けていくコンテンツを作成しました。

具体的には
1. Tobii Eye Tracker SDKによるTobii APIを使い、視線の先のディスプレイ座標を取得
2. Planeに座標をキャストし、視線の先を3D空間の座標に変換、ここにサメを配置
3. 空間の手前と奥の魚の両方にサメが影響するように、Planeをカメラの向きに高速に前後させる


## 使い方

1. 本リポジトリをクローン
2. Unity Asset Storeから[Tobii Eye Tracking SDK](https://assetstore.unity.com/packages/tools/input-management/tobii-eye-tracking-sdk-90604)をインポート
3. ECSSamples/Assets/Tobii/DemoScenes を削除
4. ECSSamples/Assets/Add EyeTracker Support/BoidExample_Add_EyeTracker_Support.unity を開く

## 追加したもの

ECSSamples/Assets/Add EyeTracker Support/
* BoidExample_Add_EyeTracker_Support.unity : サメがアイトラッカーに応じて動くように改変したBoidExample.unity
* Clear.mat : 視線の先を表す半透明なCubeのためのマテリアル
* NotFoundEyesController.cs : [未完成、未使用]アイトラッカーが目を見つけられない場合のエラーダイアログ表示スクリプト
* PlaneForCastController.cs : 視線の先の座標をキャストする板"PlaneForCast"用コントローラスクリプト
* PointingController.cs : 視線の先を"PlaneForCast"にキャストするスクリプト

## 変更したもの
* .gitignore : Tobii Eye Tracking SDKのファイルをリポジトリから無視


