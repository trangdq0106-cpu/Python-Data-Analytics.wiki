**Các branch chính ứng với các môi trường**
* Product: production
* Staging: staging
* Khi nhận 1 ticket sẽ checkout từ `production`. Sau đó merge lên `staging` để test trên môi trường Staging. Nếu ok => Sẽ thực hiện merge vào `production`

**Commit rule**
- build: xây dựng hệ thống hoặc các thay đổi phụ thuộc bên ngoài
- ci: config CI và thay đổi scripts
- docs: tài liệu
- feat: tính năng
- fix: sử dụng khi fix bug
- perf: cải thiện performance
- refactor: không sửa lỗi hoặc không thêm tính năng gì mới
- revert: reverts commit trước
- style: format, thiếu chấm phẩy, ...
- test: thêm test
đây a nhé



Ví dụ như fix: Fix bug 123 nhé ( Sau dấu : thì chữ cái đầu tiên phải viết hoa) 


--------
**Ví dụ cụ thể** : 

step 1: `git checkout -b zigexn/change_of_feed_kyujinbox` (`change_of_feed_kyujinbox` là nội dung của nhánh làm gì): hành động này sẽ tạo 
nhánh mới và chuyển sang nhánh đó luôn

step 2: coding

step 3 : `git add .` (Add tất cả các file có sự thay đổi, còn không muốn add tất cả thì thay . thành tên file muốn add)

step 4 : `git commit -m"{act}: Message"`

`{act}`:
- refactor: không sửa lỗi hoặc không thêm tính năng gì mới
- build: xây dựng hệ thống hoặc các thay đổi phụ thuộc bên ngoài
- ci: config CI và thay đổi scripts
- docs: tài liệu
- feat: tính năng
- fix: sử dụng khi fix bug
- perf: cải thiện performance
- refactor: không sửa lỗi hoặc không thêm tính năng gì mới
- revert: reverts commit trước
- style: format, thiếu chấm phẩy, ...
- test: thêm test

`Message` : là nội dung của commit, chữ cái đầu viết hoa
ví dụ:  `git commit -m"refactor: Set time test run kyujinbox"`

step 5: `git push origin tên nhánh`

**Quy trình khi xử lý conflict**

step 1: `git checkout staging` or `git checkout production`

step 2: `git checkout -b zigexn/fix_conflict_bizkomi` (`fix_conflict_bizkomi` là nội dung của nhánh làm gì): hành động này sẽ tạo 
nhánh mới và chuyển sang nhánh đó luôn

step 3: `git pull origin zigexn/feature_bizkomi` : tên nhánh phát triển khi tạo pull request tới `staging/production` bị xảy ra conflict.

step 4: Xử lý conflict.

step 3 : `git add .` (Add tất cả các file có sự thay đổi, còn không muốn add tất cả thì thay . thành tên file muốn add)

step 4 : `git commit -m"fix: Message"`

step 5: `git push origin tên nhánh`



------------
**日本語**

**主要なブランチと環境** 

* 本番：product
* ステージング：staging
* 開発：develop

まず、`product`からチェックアウトします。次に、ステージング環境でテストするために`staging`にマージします。問題がなければ、`product`にマージします。

**コミットルール**

* build：システム構築
* ci：CIの設定とスクリプト変更
* docs：ドキュメント
* feat：機能
* fix：バグを修正する
* perf：パフォーマンス改善
* refactor：バグを修正したり、新しい機能を追加したりしない
* revert：前コミットを元に戻す
* style：フォーマット
* test：テスト追加

**例**：fix：バグ123の修正（:の後ろの最初の文字は大文字にする）

**具体的な例**

ステップ1：git checkout -b zigexn/change_of_feed_kyujinbox (change_of_feed_kyujinboxはブランチの内容）：これにより、新しいブランチが作成され、そのブランチに切り替わります。

ステップ2：コーディング

ステップ3：git add　`.`（すべてのファイルを追加します。すべてを追加したくない場合は、`.`をファイル名に置き換えます。）

ステップ4：git commit -m"{act}: Message"

{act}：

* refactor：バグを修正したり、新しい機能を追加したりしない
* build：システムの構築または外部依存関係の変更
* ci：CI設定とスクリプト変更
* docs：ドキュメント
* feat：機能
* fix：バグ修正
* perf：パフォーマンス改善
* refactor：リファクタリングコード
* revert：コミットをリバートする
* style：フォーマット修正
* test：テスト追加
* Message：コミット内容

例：git commit -m"refactor: Set time test run kyujinbox"

ステップ5：git push origin ブランチ名

**コンフリクトの処理手順**

ステップ1：git checkout stagingまたはgit checkout production

ステップ2：git checkout -b zigexn/fix_conflict_bizkomi (fix_conflict_bizkomiはブランチの内容）：これにより、新しいブランチが作成され、そのブランチに切り替わります。

ステップ3：git pull origin zigexn/feature_bizkomi：リクエストブランチ名で競合が発生した場合。

ステップ4：競合を処理します。

ステップ3：git add .（変更されたすべてのファイルを追加します。すべてを追加したくない場合は、.を新規ファイル名に置き換えます。）

ステップ4：git commit -m"fix: Message"

ステップ5：git push origin ブランチ名

