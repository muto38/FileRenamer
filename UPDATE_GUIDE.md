# 「ファイル名整理くん」アップデート作業手順書

プログラムの修正や機能追加を行ったあと、新しいバージョン（例：`v1.0.0` → `v1.0.1`）をビルドして公開用 GitHub Releases（`muto38/FileRenamer`）で公開するまでの手順書です。  
この手順通りに公開すると、すでにアプリを使っている全ユーザーの PC に自動で更新通知が届きます。

---

## 💻 初回・PC移行時の開発環境セットアップ（ビルド準備）

新しい PC でビルド作業を行う場合は、事前に以下の2つをインストールしてください。

1. **Java 25（Pleiades All in One / Eclipse）**
   * `build_all.bat` は環境変数または `C:\pleiades\...\jpackage.exe` を自動検出します。
2. **Inno Setup 7（または 6）**
   * Inno Setup 公式サイト（ `https://jrsoftware.org` ）から `innosetup-7.x.x.exe` をダウンロードしてインストールします（インストール先は標準のままで問題ありません）。
   * 標準で日本語言語ファイル（`Japanese.isl`）が同梱されているため、追加ファイルは不要です。
   * `build_all.bat` が標準フォルダから `ISCC.exe` を自動検出するため、環境変数の手動設定は不要です。

---

## 📋 アップデート作業チェックリスト（全5ステップ）

- [ ] **Step 1**: `AutoUpdater.java` のバージョン番号を更新する
- [ ] **Step 2**: Eclipse から実行可能 JAR ファイルを書き出す
- [ ] **Step 3**: `ファイル名整理くん_installer.iss` のバージョン番号を更新する
- [ ] **Step 4**: `build_all.bat` を実行して `FileRenamer_Setup.exe` を生成する
- [ ] **Step 5**: 公開リポジトリの GitHub Releases に新しいタグと `FileRenamer_Setup.exe` を公開する

---

## 🛠️ 各ステップの詳細手順

### Step 1：`AutoUpdater.java` のバージョン番号を更新する
1. Eclipse で `src/sampleJFrame/AutoUpdater.java` を開きます。
2. 20行目付近の `CURRENT_VERSION` を新しいバージョン番号に書き換えて保存（`Ctrl + S`）します。
   ```java
   // 例：1.0.0 から 1.0.1 に変更（先頭に "v" は付けない）
   public static final String CURRENT_VERSION = "1.0.1";
   ```

---

### Step 2：Eclipse から実行可能 JAR ファイルを書き出す
1. Eclipse のパッケージ・エクスプローラーでプロジェクトを右クリックし、**「エクスポート」→「Java」→「実行可能 JAR ファイル（Runnable JAR file）」** を選択します。
2. 以下の設定で「完了」をクリックします（上書き確認が出たら「はい」を選択）。
   * **起動構成**: `Sample - sampleJFrame`
   * **エクスポート先**: `<ビルド用フォルダ>\app\FileRenamer.jar`
   * **ライブラリー処理**: **「生成される JAR に必須ライブラリーを抽出」** を選択

---

### Step 3：インストーラー設定（`.iss`）のバージョン番号を更新する
1. `<ビルド用フォルダ>\ファイル名整理くん_installer.iss` をメモ帳で開きます。
2. 3行目の `AppVersion` を Step 1 と**まったく同じ番号**に書き換えて保存（`Ctrl + S`）します。
   ```ini
   AppVersion=1.0.1
   ```

---

### Step 4：`build_all.bat` を実行してインストーラーを生成する
1. `<ビルド用フォルダ>\build_all.bat` をダブルクリックします。
2. 黒い画面（コマンドプロンプト）が開き、以下の処理が自動で進みます（約30〜60秒）。
   * `[1/3]` 古い出力フォルダの削除
   * `[2/3]` `jpackage` によるアプリ本体（`.exe` と実行環境）の生成
   * `[3/3]` Inno Setup によるインストーラーのコンパイル
3. **「すべてのビルドが完了しました！」** と表示されたら、何かキーを押して画面を閉じます。
4. `<ビルド用フォルダ>\installer\FileRenamer_Setup.exe` が最新の日時に更新されていることを確認します。

---

### Step 5：公開リポジトリの GitHub Releases で新しいバージョンを公開する
1. ブラウザで公開用リポジトリの Releases ページ（ `https://github.com` ）を開きます。
2. 右上の **「Draft a new release」** をクリックします。
3. 以下の4箇所を入力・添付します。
   * **Choose a tag（タグ名）**: クリックして **`v1.0.1`**（`v` の直後にドットなし）と入力し、「Create new tag: v1.0.1 on publish」を選択します。
   * **Release title（タイトル）**: `v1.0.1`（または「v1.0.1 バグ修正・機能追加」など）を入力します。
   * **Describe this release（説明欄）**: 今回の変更点・修正内容を箇条書きで記入します。
   * **Attach binaries...（ファイルの添付）**: 一番下の点線枠に、Step 4 で生成した **`FileRenamer_Setup.exe`** をドラッグ＆ドロップしてアップロードします。
4. 下部の **「Set as the latest release」** にチェックが入っていることを確認し、緑色の **「Publish release」** ボタンをクリックすれば公開完了です。

---

## ⚠️ 注意事項・トラブルシューティング

* **バージョン番号の表記ルール**:
  * コード内（`CURRENT_VERSION`）と `.iss`（`AppVersion`）は **`1.0.1`**（`v` なし）
  * GitHub Releases のタグは **`v1.0.1`**（`v` あり・ドットなし）
  * 数字は必ず以前より大きくしてください（例：`1.0.0` → `1.0.1` → `1.1.0`）。小さい番号や同じ番号だと、ユーザー側に更新通知が届きません。
* **公開直後の動作確認**:
  * 旧バージョンがインストールされている PC で「ファイル名整理くん」を起動し、数秒後に **「新しいバージョン（v1.0.1）が公開されています」** とダイアログが出れば成功です。
* **リポジトリ管理の注意**:
  * 生成された `FileRenamer_Setup.exe` はリポジトリのコード一覧（`main` ブランチ直下）にはコミットせず、必ず **Releases の「Attach binaries」にのみ添付** してください。
* **ビルドエラーが出た場合**:
  * `app` フォルダの中に `FileRenamer.jar` 以外のファイル（`.cfg` や `.exe` など）が混ざっていないか確認してください。
  * Inno Setup 7 および Java 25（Pleiades）がインストールされているか確認してください。
