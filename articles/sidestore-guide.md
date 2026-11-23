# SideStore 完全インストール・ユーザーズガイド

脱獄不要でiOSにアプリをサイドロードできる、**AltStoreの派生(フォーク)**。最大の特徴は「**初回セットアップ時だけ**パソコンが必要で、その後はWi-Fiだけで7日ごとの自動更新が完結する」こと。

公式: [sidestore.io](https://sidestore.io) ／ ドキュメント: [docs.sidestore.io](https://docs.sidestore.io) ／ [GitHub](https://github.com/SideStore/SideStore)

---

## 必要なもの

- パスコード設定済みの iPhone / iPad / iPod touch(**iOS/iPadOS 15.0以降**)
- パソコン(Windows 8以降 / macOS High Sierra以降 / 最新のLinux / 未登録のChromebook)— **初回インストール時のみ**
- Apple Account(Apple ID)
- **Wi-Fi接続**(モバイル回線では不可。初回セットアップ・7日ごとの更新とも必須)
- 多少の時間的余裕(トラブルシューティング込みで)

---

## STEP 1: 端末側の事前準備(LocalDevVPN)

SideStoreは端末内で完結する専用VPNを使って内部サービスと通信する仕組み。

1. App Store または AltStore PALのソースから **LocalDevVPN** アプリをインストール
2. アプリを開き「Connect」をタップ
3. 「VPN構成を許可しますか」と聞かれたら **「許可」** → パスコード入力

> このVPNは、SideStoreでアプリのインストール・更新・リフレッシュを行うたびに**毎回ONにしておく必要**があります。

---

## STEP 2: パソコンで iloader を使ってSideStoreを導入

1. お使いのOS(macOS / Windows / Linux / Chromebook)に対応した **iloader** をダウンロード・インストール
2. iPhoneをUSBケーブルでパソコンに接続し、「このコンピュータを信頼しますか」が出たら信頼してパスコード入力
3. iloaderを起動
4. **Apple Accountでサインイン**(端末に紐づくApple IDである必要はない。大文字小文字を区別するので注意)
5. 接続した端末を選択
6. **「Install SideStore (Stable)」を選択**

> iloader自体の不具合に関する質問は、SideStore公式ではなく **idevice Discord** サーバーのサポート範囲です。

---

## STEP 3: iPhone側で信頼・Developer Mode有効化

お使いのiOSバージョンによって手順が少し異なります。

### iOS/iPadOS 15.0〜17.7.7 共通の流れ
1. **設定** → **一般** → **VPNとデバイス管理**
2. 「Developer App」欄にある、自分のApple Account名のプロファイルを選択
3. **「"〇〇"を信頼」** → **「許可して再起動」**
4. パスコードを入力して確定
5. **設定** → **プライバシーとセキュリティ** を開き、一番下までスクロール
6. **「Developer Mode」をON** → 端末が再起動する

### iOS/iPadOS 18.0以降
基本的な流れは同じですが、画面文言が一部異なる場合があります(「VPNとデバイス管理」の位置や確認ダイアログの表記など)。表示に従って進めてください。

---

## STEP 4: SideStoreの初回セットアップ完了

1. **LocalDevVPN** を開いて「Connect」(VPNをON)
2. **SideStore** を開く
3. iloaderで使ったのと同じ **Apple Accountでサインイン**
4. 「My Apps(マイアプリ)」タブを開く
5. SideStoreの右にある **「7 DAYS」のカウンターをタップ** → 手動リフレッシュが走り、セットアップが完了する
   - 「署名証明書を失効/新規作成しますか」と聞かれたら **「Yes」または「Refresh Now」**
6. 成功すると、通知と共にホーム画面に戻される。数秒でSideStoreが再度使えるようになる

> ⚠️ 端末をアップデート・初期化すると、ペアリングファイルが失効することがあります(Appleの仕様により不定期に起きることも)。その場合は同じ手順でペアリングをやり直してください。

---

## 日常の使い方

### アプリを追加する
- 「ソース(Sources)」からIPAを配布しているリポジトリを追加するか、直接 `.ipa` ファイルを開いてサイドロード
- 公式コミュニティソース: `https://community-apps.sidestore.io/sidecommunity.json`

### 7日ごとの更新
- LocalDevVPNをONにしておけば、SideStoreがバックグラウンドで自動リフレッシュ
- 自動更新が効かない場合は「My Apps」で各アプリの日数カウンターを手動タップ

### JITが必要なアプリ(エミュレータ等)を使う場合
| iOSバージョン | 方法 |
|---|---|
| iOS/iPadOS 16以下 | 「My Apps」でアプリを長押し →「Enable JIT」 |
| iOS/iPadOS 17.4以上 | SideStore 0.6.2以降、または **StikDebug**(旧StikJIT)を使用 |

---

## 無料Apple IDの制限と回避策

| 制限 | 内容 |
|---|---|
| 同時インストール数 | SideStore本体を含め**最大3アプリ**まで |
| 週あたりの新規インストール(App ID)数 | **週10個**まで |
| 証明書の有効期限 | **7日**(自動/手動リフレッシュが必要) |

**回避策:**
- **Apple Developer Program($99/年)**に加入 → 3アプリ制限が外れ、有効期限も365日に延長
- **LiveContainer** を使う(コンテナ内でアプリを動かし、実質的にApp ID枠を消費しない)
- iOS 18 db5 / 18.0.1以下限定で **SparseRestore** エクスプロイトを使い3アプリ制限を回避(App ID週10個制限は回避不可)

---

## よくあるトラブル

| 症状 | 原因・対処 |
|---|---|
| ログインできない・エラーが出る | Anisetteサーバーの一時的なダウンが主な原因。設定アプリ内SideStoreの「Anisette URL」を変更して公式サーバーに切り替える |
| アカウントがロックされる | 古い/共有されすぎているAnisetteサーバーが原因のことが多い。公式サーバーか自前のanisette-v3-serverを使う |
| 初回インストール後、動作がおかしい | 「はじめに一度SideStore自身をリフレッシュしてから他のアプリをサイドロードする」のが推奨。iloaderは別のgroupIDでインストールするため |
| iPhone/iPadにMac/MacBookが身に覚えなく追加される | Anisetteサーバーがログイン支援のために自動生成する**実在しない仮想Mac**。個人情報は送信されないため無害 |
| アプリ更新に「pacer test」と表示される | メジャーバージョン間の互換性テスト用の名残。リリース後も出る場合はSideStoreを再インストールするかバグ報告 |

---

## サインインが「503 Service Temporarily Unavailable」で失敗する場合(2026年11月確認の不具合と回避策)

Apple側のGSA認証サーバーが、SideStoreが送信する `X-Mme-Client-Info` ヘッダー内の `macOS;` という文字列を拒否し、素のHTML(`503 Service Temporarily Unavailable ... Apple`)を返してくることがある([SideStore/SideStore#1745](https://github.com/SideStore/SideStore/issues/1745))。単なるApple側の一時障害に見えるが、実態はヘッダー内容が原因であることが多い。ユーザー側で見つかった未検証・非公式の回避策だが、複数人が成功を報告している。

この不具合は連鎖することが多く、1つ直しても次のエラーが出る。順番に対処する:

### 1. 503(ヘッダー拒否)への対処
1. Settings → **User Customizations** → **On-Device Anisette** をOFF → アプリ再起動
2. Settings → **Anisette Servers** → `SideStore (New)` または `https://mac-ani.jkcoxson.com` を選択
3. 同じ画面で **Enable Auto Rotation** をOFF
4. Settings → **Anisette Client Configuration** → **Remote Server Sync** → **Fetch**
5. **Client Info** 欄の文字列中、`macOS;26.6;25F84` のような部分を `Mac OS X;26.6;25F84` に書き換える(`macOS` → `Mac OS X`。数字部分は現在のmacOSバージョン表記のままでよい。User Agentは変更不要)
6. **Save as Overrides** をタップ
7. **Reset adi.pb**(ヘッダー上書きを保持するオプションがあればONのまま)
8. アプリを強制終了→再起動してサインインを再試行

⚠️ **「Reset to Defaults」ボタンは絶対に押さない**(上書きしたヘッダーが `macOS;` に戻ってしまう)。

### 2. `-22410`(Try again. -22410)への対処
503は消えたがこのエラーに変わる場合、Client Infoがまだ古いmacOSバージョン表記(`10.12.6;16G29` など)になっていないか確認し、現行バージョン表記に直した上で、上記手順5〜8(Save as Overrides → Reset adi.pb)をもう一度やり直す。

### 3. 証明書の上限超過(Revoke Certificates画面)への対処
無料Apple IDは**開発証明書を同時に2つまで**しか持てない。新しい証明書を作ろうとすると、既存の証明書(iloaderやSideInstallerなど過去に使ったツールのもの)の一覧が出て失効を求められる。**現在使っていないツールの証明書を選んで Revoke** すればよい(そのツールで署名した過去のアプリは動かなくなるが、再署名すれば復活可能)。

### 4. 「could not determine this device's UDID. Please replace your pairing using iloader」への対処
SideStore自体の古いペアリングファイル解決バグ(UDID検出失敗)。iloaderでの再ペアリングを指示されるが、代わりに以下の方法でも直ることが報告されている([#1745](https://github.com/SideStore/SideStore/issues/1745) コメントFayeReagan):

1. **lockdown形式**のペアリングファイルを先にインポート
2. 続けて**RemotePairing形式**(`.rppairing` または拡張子を `.mobiledevicepairing` にリネームしたもの)のペアリングファイルをインポート

Mac側で `pymobiledevice3` が使える場合、以下で両方の形式を自前生成できる:

```bash
pip install pymobiledevice3
pymobiledevice3 lockdown save-pair-record lockdown_pairing.plist
```

RemotePairing形式は `~/.pymobiledevice3/remote_<UDID>.plist` に保存されている `public_key` / `private_key` / `peer_alt_irk` を、SideStoreが読む `identifier`(`uuid.uuid3(uuid.NAMESPACE_DNS, <ホスト名>)` で算出される固定値)/ `public_key` / `private_key` / `alt_irk` というキー名のplistに詰め替えれば作れる。

両方をAirDropやiCloud Drive経由で端末に送り、SideStoreのペアリングファイル選択画面で**lockdown形式→RemotePairing形式の順**でインポートすると、UDID検出に成功することがある。

### 5. 「Resign SideStore」(Signing certificate mismatch detected)への対処
iloaderや手動のXcode署名など、SideStore以外のツールで現在インストールされている場合に出る。**「Resign Now」**を選び、拡張機能(ウィジェット等)がある場合は **「Keep App Extensions (Use Main Profile)」**(App ID枠を節約できる)を選べばよい。「The network connection was lost」で失敗してホーム画面に戻されても、これは再署名処理に伴う正常な一時的終了であることが多く、数秒待ってアプリを開き直せば完了している。

---

## AltStore/Sideloadlyからの移行

既存のAltStoreやSideloadlyでサイドロードしたアプリは、**元のアプリを削除せずに**同じ(または更新版の)IPAをSideStoreでサイドロードすれば、データを保持したままSideStoreの管理下に移行できる。

---

## まとめ: AltStoreとの違い

| | AltStore (Classic) | SideStore |
|---|---|---|
| 初回セットアップ | PC(AltServer)が必要 | PC(iloader)が必要 |
| 7日ごとの更新 | **PCがWi-Fi上で起動している必要あり** | **PC不要**(LocalDevVPN + Wi-Fiのみ) |
| JIT有効化 | 別途ツールが必要な場合あり | アプリ内 or StikDebug連携 |

日常的にPCをつけっぱなしにしない運用なら、SideStoreの方が圧倒的に扱いやすい。

---

出典: [SideStore公式ドキュメント](https://docs.sidestore.io)（Prerequisites / Install / FAQページ、2026年10月時点の内容）。手順は更新される可能性があるため、実行前に公式ドキュメントの最新版も確認してください。
