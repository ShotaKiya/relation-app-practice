# relation-app-practice

## 概要
COACHTECH 教材 Tutorial 9-5「リレーション ハンズオン演習」で作成した成果物です。
- 投稿一覧→詳細ページへのリレーションシップを実施しました。

## 使用技術
- PHP 8.x
- Laravel 10.x
- Eloquent ORM（hasMany / belongsTo / belongsToMany）
- MySQL

## 学んだこと
- コントローラーのEager Loadingとタグ絞り込みを実装とても時間を要して見本も参照しながら実施した。
- indexとshowでpostのスペルミスを行い一覧のページに戻れないエラーに遭遇した。
- 多対多のリレーションを復習が必要
- マイグレーションの作成をする際のスペルミスがあったためsail artisan freshを実施し作成をし直した。

## 動作確認
http://localhost/posts