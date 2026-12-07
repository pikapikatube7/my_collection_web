My Collections - Firebase同期版

1) index.html と firebase-config.js を、GitHub Pagesリポジトリの既存ファイルと置き換えます。
2) firebase-config.js の YOUR_... をFirebase ConsoleのWebアプリ「Config」の値に置き換えます。
3) GitHubへ commit/push してPagesの更新を待ちます。
4) Firebase Authenticationでメール/パスワードとGoogleが有効であることを確認します。
5) Firestoreのルールは、このZIPの firestore.rules の内容と一致させます。

データ構造:
users/{ログインUID}/collections/{collectionId}
各ドキュメントに name と items 配列を保存します。

初回ログイン時:
- クラウドが空で、この端末に旧アプリのデータがあれば、移行確認が表示されます。
- 移行前のローカルデータは localStorage の my-collections-before-firebase にバックアップします。
- クラウドに既存データがある場合はクラウド側を表示し、ローカルデータを自動上書きしません。

注意:
- 画像アップロードは未実装です（Cloud Storageは使用しません）。
- GitHub Pagesの公開URLは https://pikapikatube7.github.io/my_collection_web/ を想定しています。
- firebase-config.js はWeb用設定です。秘密鍵・サービスアカウントJSONを入れないでください。
- Firebase Consoleでのルール公開後、ログインとデータ同期をテストしてください。
