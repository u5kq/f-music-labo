# F.music labo

**Discover. Learn. Play. — 音楽を知り、学び、奏でる。**

folio 傘下の総合音楽学習・教育・演奏・制作プラットフォーム。

## 現在の開発状況

初期フロントエンドを構築しました。現在は静的Webアプリです。ゲストモードの学習記録は利用端末のブラウザ内に保存されます。認証・クラウド同期・教師ポータル・AI機能・音声解析などは未接続です。

## 初期版に含まれるもの

- レスポンシブなアプリシェルとナビゲーション
- 12 Labsの一覧・検索
- 学習ダッシュボード
- 基礎知識のサンプルクイズ
- 正答時のXP・学習記録（ブラウザ内保存）
- Music Libraryの準備中コンテンツ表示
- My Music・設定画面

## 12 Labs

1. Score Lab — 楽譜・譜読み
2. Theory Lab — 楽典・音楽理論
3. Rhythm Lab — リズム・拍子
4. Ear Lab — 聴音・音感
5. Instrument Lab — 楽器学
6. Band Lab — 吹奏楽・合奏
7. Performance Lab — 演奏技術
8. Composition Lab — 作曲・編曲
9. History Lab — 音楽史
10. Academic Lab — 専門音楽学
11. Kids Music Lab — 子ども音楽
12. Exam Lab — 試験・入試対策

## 公開方法

Repository Settings → Pages → Deploy from a branch → main / root を選択して保存するとGitHub Pagesで公開できます。

## 開発方針

全機能を一つのプロジェクトとして統合しつつ、機能単位で実装・検証します。未実装機能は完成済みと表示せず、データの正確性・アクセシビリティ・プライバシー・端末対応を重視します。

## 技術方針

初期版はHTML / CSS / JavaScriptによる静的構成です。認証・永続データベース・AI・音声処理などは、要件と安全性を確認したうえで段階的に導入します。秘密鍵やAPIキーを公開リポジトリにコミットしないでください。
