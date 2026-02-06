# SkyShare ⚡ - P2P High-Speed File Transfer

サーバーを経由せず、ブラウザ同士を直接つないでファイルを転送するWebアプリケーションです。
WebRTC技術を使用することで、**「容量制限なし」「サーバーへのアップロード不要（プライバシー保護）」「高速転送」**を実現しました。

**👉 [デモサイトはこちら (Demo URL)](https://kobayasiayumu.github.io/SkyShare/)**

## ✨ 特徴 (Features)

* **Serverless Architecture**: ファイルデータはサーバーを一切経由せず、ユーザー間（P2P）で直接送受信されます。
* **Privacy First**: データが第三者のサーバーに保存されることはないため、機密性の高いファイルも安全に送れます。
* **No File Size Limit**: サーバーのストレージ制限を受けないため、理論上はブラウザが扱えるサイズの限界まで送信可能です。
* **Simple UX**: 面倒な登録は不要。発行されたIDを相手に教えるだけで接続完了です。

## 🛠 使用技術 (Tech Stack)

* **Frontend**: HTML5, CSS3, JavaScript (Vanilla JS)
* **Communication**: WebRTC (via [PeerJS](https://peerjs.com/))
    * **DataChannel**: 映像や音声ではなく「バイナリデータ（ファイル）」の転送に使用
* **Data Handling**:
    * **Blob API**: ファイルをバイナリデータとして操作
    * **URL.createObjectURL**: 受信したバイナリデータからダウンロードリンクを動的に生成

## 🚀 仕組み (Architecture)

通常のファイル転送サービスと異なり、以下のような通信フローを採用しています。

1.  **Signaling**: お互いの接続情報（IPアドレスなど）の交換のみ、PeerJSのシグナリングサーバーを使用します。
2.  **P2P Connection**: 接続確立後は、サーバーを介さずブラウザ同士が直接パイプ（DataChannel）を形成します。
3.  **Direct Transfer**: ファイルデータをパケットとして直接相手に送信します。

## 📖 使い方 (How to use)

このアプリは2つのデバイス（または2つのブラウザタブ）で使用します。

1.  **送信側**: アプリを開き、「あなたのID」をコピーして相手に送ります。
2.  **受信側**: アプリを開き、「相手のID」を入力して「接続する」ボタンを押します。
3.  **接続完了**: 「✅ 接続成功！」と表示されたらパイプが開通しています。
4.  **転送**: どちらかの画面でファイルを選択し、「送信」ボタンを押すと即座に相手にファイルが届きます。

## 👨‍💻 Author

* GitHub: [@AYUMU](https://github.com/KobayasiAyumu)
* Student at Human Academy IT College

---
&copy; 2026 SkyShare Project
