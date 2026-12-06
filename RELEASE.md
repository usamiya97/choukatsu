# リリース手順書（v1・無料・AIなし）

> 対応タスク: [TODO.md](TODO.md) の **35. リリース（無料・AIなし）**
> 前提: macOS / Expo SDK 57 + Expo Router / EAS Build。ストアの説明文に「AI」は書かない
> （今の配線では `lib/store.tsx` から LLM 層を呼んでいない。DESIGN §19）
>
> 検証実施日: 2026-10-03

---

## 進捗

| | 項目 | 状態 |
|---|---|---|
| 1 | データ生成・テスト・型チェック | ✅ 通過（181件） |
| 1 | バンドルが実際に作れるか | ✅ `expo export` 成功（iOS 3.2MB / Android 3.4MB） |
| 1 | APIキーがバンドルに入らないか | ✅ 混入0件・`sk-ant-` の文字列も無し |
| 1 | 通信コードが無いこと | ✅ `fetch`/XHR/axios/WebSocket なし＝記録は端末外に出ない |
| 1 | `expo-doctor` | ✅ 21/21 通過（パッチ版の差分を解消済み） |
| 2 | 起動画面（スプラッシュ） | ✅ 設定した（未設定で白画面になっていた） |
| 2 | アイコンの要件 | ✅ 1024×1024・アルファなし |
| 2 | バージョン | ✅ `1.0.0` に変更（app.json / package.json） |
| 2 | プライバシーポリシー本文 | ✅ 草案 [docs/privacy.md](docs/privacy.md)（連絡先だけ空欄） |
| 2 | ストア掲載文の草案 | ✅ 下記フェーズ2に用意 |
| 4 | `eas.json` | ✅ 作成した（`eas build:configure` は不要） |
| — | **実機での一周** | ⛔ **あなたの作業**（通知は開発ビルドが必須） |
| — | **スクリーンショット** | ⛔ **あなたの作業**（Xcode 未インストール・下記参照） |
| — | **開発者登録・EASログイン・提出** | ⛔ **あなたの作業**（支払いと本人確認が必要） |

### ⛔ あなたにお願いする作業（この5つが残り）

1. **Apple Developer Program の登録**（$99/年・本人確認に数時間〜数日）
   → 待ち時間が出るので**今すぐ申請するのが得**: https://developer.apple.com/programs/enroll/
2. **Google Play Console の登録**（$25・一度だけ） → ⚠️ **下の「Androidは先に読む」を必ず確認**
3. **EAS のログイン**（`npm install -g eas-cli` → `eas login`。Expoアカウントが無ければ作成）
4. **実機で一周触る**（フェーズ1のチェックリスト。特にお通じの通知）
5. **スクリーンショットの撮影**と、**プライバシーポリシーの公開**（URLが必要）

### ⚠️ Androidは先に読む（計画に影響する）

個人（法人でない）開発者アカウントを**新しく作る場合**、本番公開の前に
**クローズドテストを一定人数×14日間連続**で実施することが求められる。
人数は時期によって変わっている（20名→12名に緩和された経緯がある）ので、
**登録時に Play Console の案内で現在の条件を確認**してほしい。

つまり **Android はテスターを集める時間が別途かかる**。
→ **iOS を先に出す**。Android は Play Console 登録とテスター募集を並行で始めておく。

---

## フェーズ1: コードを出荷可能な状態にする

### 自動で確認できる部分（✅ 実行済み・変更したら再実行する）

```bash
npm run build:data   # data/*.csv → JSON。成分表との全件突き合わせで1件でも不整合があれば落ちる
npm test             # 181件。モックなし
npm run typecheck    # tsc --noEmit
npm run dryrun       # 6シナリオの画面文言・数字を目視
npx expo-doctor      # 設定とパッケージ版の整合（21/21）
```

バンドルが壊れていないかと、鍵の混入を見たいときは:

```bash
npx expo export --platform all   # dist/ に .hbc が出る（dist/ は gitignore 済み）
```

### ⛔ 実機での一周（あなたの作業）

Expo Go (`npm start` → QRコード) で大半は見られる。ただし**お通じの通知は Expo Go の
Android では鳴らない**（SDK 53以降で非対応）ので、開発ビルドが必要:

```bash
eas build --profile development --platform ios
eas build --profile development --platform android
```

`expo-dev-client` は導入済みなので、このプロファイルはそのまま使える。
一度ビルドして端末に入れれば、JSの変更は再ビルドなしで反映される。

チェックリスト（TODO.md「次にやるなら」1番と同じ）:

- [ ] タブ5枚のラベルが潰れない（「ふりかえり」が11px）
- [ ] 記録→キャラが跳ねる・触覚が鳴る
- [ ] **お通じの通知が設定した時刻に鳴る**（iOS・Android 両方）
- [ ] 通知をタップすると `/stool` に着地する
- [ ] 書き出し→読み込みが一周する（共有シート・ファイル選択）
- [ ] 自由文入力の確認画面の使い勝手（`npm run dryrun:parse` で辞書の命中傾向は事前に見られる）
- [ ] **起動画面から本画面への色の段差が無い**（今回スプラッシュを入れたので初回確認）
- [ ] 明るい場所で文字が読める（ライト固定）

---

## フェーズ2: ストア掲載に必要な素材

### アイコン（✅ 要件は満たしている）

| ファイル | 寸法 | 用途 |
|---|---|---|
| `assets/icon.png` | 1024×1024・アルファなし | App Store（そのまま使える） |
| `assets/android-icon-*.png` | 512×512 / 432×432 | Android アダプティブアイコン |

⛔ **Google Play のフィーチャーグラフィック 1024×500 は未作成**（必須）。
キャラクター＋「食物繊維だけ記録する」程度の1枚を作る必要がある。

### ⛔ スクリーンショット（あなたの作業）

**この Mac には Xcode も Android Studio も入っていない**（確認済み）ため、
シミュレータでの撮影ができない。選択肢は2つ:

| 方法 | 必要なもの | 備考 |
|---|---|---|
| **A. Xcode を入れる** | App Store から無料・約7〜15GB | iPhone 17 Pro Max シミュレータで6.9インチの正寸が撮れる。**おすすめ** |
| **B. 実機で撮る** | 6.9インチ級のiPhone | 手持ちの機種が小さいとApp Storeの要求サイズに足りない |

必要サイズ（提出直前に最新要件を確認する）:
- iOS: **6.9インチ必須**（1320×2868 または 1290×2796）。他サイズはAppleが縮小してくれる
- Android: Phone 最低2枚（推奨 1080×1920 以上）＋ フィーチャーグラフィック 1024×500

撮影コマンド:

```bash
xcrun simctl io booted screenshot ~/Desktop/shot1.png   # iOSシミュレータ（Xcode導入後）
adb exec-out screencap -p > ~/Desktop/shot1.png          # Android実機/エミュ
```

掲載する4枚の候補（キャラの見た目が最大の訴求）:
1. ホーム（キャラ＋メーター＋提案1つ）
2. 記録（よく食べるものの1タップ）
3. ふりかえり（日ごとの繊維とお通じ・前の7日との比較）
4. 図鑑（減らない軸）

### プライバシー表記（✅ 本文は用意済み）

本文: **[docs/privacy.md](docs/privacy.md)**。⛔ **連絡先メールアドレスだけ空欄**なので埋める。

根拠はコードで確認済み（通信コードが1行も無い・AsyncStorage と SecureStore のみ）なので、
両ストアで**「データを収集していません」と答えられる**。

⛔ **公開してURLを得る作業が必要**（両ストアで必須項目）。一番簡単な手順:

```bash
# GitHub に push 済みのリポジトリで、Settings → Pages → Source を
# 「Deploy from a branch」/ branch: main / folder: /docs にする
# → https://<ユーザー名>.github.io/<リポジトリ名>/privacy.html で公開される
```

⚠️ リポジトリを public にする必要がある点に注意（非公開にしたいなら Notion の公開ページでもよい）。

**App Store Connect のプライバシーラベルの答え方**

| 質問 | 答え |
|---|---|
| データを収集しますか | **いいえ（No, we do not collect data from this app）** |
| トラッキング | なし |

**Google Play データセーフティの答え方**

| 質問 | 答え |
|---|---|
| ユーザーデータを収集・共有しますか | **いいえ** |
| データ削除の手段があるか | アプリ内（設定→すべて消す）で削除可。サーバ保管なし |

⚠️ 「収集なし」と答える以上、**あとから解析SDK（Firebase Analytics等）を入れるときは
この回答を直す必要がある**。v1では入れない。

⚠️ Android の権限に `READ/WRITE_EXTERNAL_STORAGE`（記録の書き出し用）と `INTERNET`
（Expoの既定）が入る。審査で用途を聞かれたら「記録ファイルの書き出し・読み込み」と答える。
通信は実際に行っていない。

### ⛔ App Store の「サポートURL」も必須

プライバシーポリシーとは別に**サポートURL**の提出が必要。
`docs/` に1枚足して同じ GitHub Pages で出すのが手軽（問い合わせ先と既知の制限を書く程度でよい）。

### ストア掲載文の草案（AIに触れない・効能を断定しない）

**アプリ名**（App Store 30文字以内 / Google Play 30文字以内）

```
腸活 - 食物繊維の記録と育成
```

**サブタイトル**（App Store・30文字以内）

```
食物繊維だけ記録して腸を育てる
```

**簡単な説明**（Google Play・80文字以内）

```
食物繊維だけを記録するアプリ。1タップで記録して、腸のキャラクターを育てる。
```

**キーワード**（App Store・100文字以内・カンマ区切り）

```
腸活,食物繊維,腸内環境,腸内フローラ,お通じ,便通,食事記録,健康管理,習慣,育成,水溶性,不溶性
```

**説明文**（両ストア共通で使える）

```
食物繊維だけに絞った記録アプリです。
カロリーもPFCも記録しません。食物繊維の量だけを見ます。
記録すると、腸のキャラクターが「7日間の平均」で育ちます。

■ 1タップで記録
178品目のプリセットから選ぶだけ。量は0.5刻みで調整できます。
食物繊維の量は日本食品標準成分表（八訂）増補2023年から計算しています。

■ 水溶性と不溶性を分けて見る
食物繊維は2種類あり、はたらきが違います。
・菌のごはん（水溶性）― 腸の菌のエサになる
・おそうじ（不溶性）― かさを増やす
目安は1:2。どちらかに偏っているときは画面がお知らせします。

■ 切れないつくり
連続記録日数（ストリーク）はありません。
記録しなかった日を0gとして数えることもしません。平均は記録した日だけで出します。
しばらく開かなくても、戻ってきたところから積み直せます。

■ お通じの記録
回数と便の形（7段階）を記録できます。
「出なかった日」と「記録しなかった日」は区別します。
お通じはキャラクターの育ち方には影響しません。

■ 端末の中だけで完結
記録をサーバに送りません。アカウント登録も不要です。
機種変更のときは、記録を書き出して新しい端末で読み込めます。

■ 無料
アプリ内課金も広告もありません。

※ 本アプリは医療機器ではなく、診断・治療を目的としたものではありません。
　 体調に不安がある場合は医療機関にご相談ください。
```

**カテゴリ**: App Store = ヘルスケア/フィットネス / Google Play = 健康＆フィットネス
**価格**: 無料（アプリ内課金なし）

---

## フェーズ3: Apple / Google の開発者登録（⛔ あなたの作業）

| | Apple Developer Program | Google Play Console |
|---|---|---|
| 費用 | $99/年 | $25（一度だけ） |
| 登録先 | https://developer.apple.com/programs/enroll/ | https://play.google.com/console/signup |
| 待ち時間 | 本人確認で数時間〜数日 | 登録自体は早いが**クローズドテスト14日**が別途 |
| 必要なもの | Apple ID・（法人なら）D-U-N-S番号 | Googleアカウント |

**Apple を先に申請する**（本人確認の待ちが読めないため）。
公開は iOS 先行、Android はテスター期間を見てあとから。

---

## フェーズ4: EAS のセットアップ

`eas.json` は**作成済み**なので `eas build:configure` は不要。中身と選んだ理由:

| プロファイル | 用途 | 設定の理由 |
|---|---|---|
| `development` | 実機で通知を確認する | `developmentClient: true`＋`expo-dev-client` で、JSの変更を再ビルドなしで試せる |
| `preview` | 審査を通さず関係者に配る | `distribution: internal` |
| `production` | ストア提出 | `autoIncrement: true` でビルド番号を自動加算 |

`cli.appVersionSource: "remote"` にしてあるので、**ビルド番号はEASが管理**し、
表示バージョン（`app.json` の `version`）だけ手で上げる形になる。

⛔ あなたの作業:

```bash
npm install -g eas-cli   # または npx eas-cli で毎回呼ぶ
eas login                # Expoアカウント
eas whoami               # ログイン確認
```

初回の `eas build` で **Apple の署名証明書／Android の keystore を作るか**聞かれる。
**「Let Expo handle it」を選ぶ**（Apple Developer Program のアカウントでログインすれば
EAS が証明書を作って保管する。Xcode は不要）。

> `.env` は gitignore 済みなので、EAS Build のアップロード対象に入らない（git基準）。
> 鍵がビルドサーバに渡ることはない。

---

## フェーズ5: 本番ビルド

```bash
# app.json の version は 1.0.0 済み。ビルド番号は EAS が自動で付ける
eas build --profile production --platform ios
eas build --profile production --platform android
```

- 初回のiOSビルドは証明書発行待ちで時間がかかることがある
- `.ipa` / `.aab` を手元に落とす必要はない（次のフェーズでEASから直接送る）
- ビルド前に必ずフェーズ1のコマンドを通す（`build:data` の成分表突き合わせがここでも効く）

---

## フェーズ6: 提出

### iOS → App Store Connect

```bash
eas submit --platform ios --latest
```

1. 先に App Store Connect で**新規アプリを作成**（Bundle ID: `com.chokatsu.app` / 名前「腸活」/ SKU任意）
2. `eas submit` でビルドをアップロード
3. **TestFlight の内部テスターに配布**（審査不要・即配布）→ 実機で最終確認
4. スクリーンショット・説明文・プライバシーラベル・サポートURL・価格（無料）を入力
5. 審査に提出

### Android → Google Play Console

```bash
eas submit --platform android --latest
```

1. Play Console でアプリを作成し、**まず内部テスト**トラックにアップロード
2. データセーフティ・コンテンツレーティング（IARC質問）・対象年齢層を入力
3. ⚠️ 個人アカウント新規の場合は**クローズドテスト期間**を満たしてから本番申請

> 初回の `eas submit --platform android` は Google Service Account キーの作成を求められる。
> 画面の案内どおりに Play Console で作って JSON を渡す（EASが手順を出す）。

---

## フェーズ7: 審査で詰まりやすい点（このアプリ特有）

- **効能の断定**: 「便秘が治る」「医学的に証明」等は書かない。説明文の草案は
  「記録して育てる」に留めてあり、末尾に医療機器でない旨を入れてある
- **AIへの言及**: 説明文・スクショ・キーワードに書かない（LLM層は配線を外している）
- **通知の許可を求めるタイミング**: オンボーディングで時刻を聞くだけにし、OSの許可ダイアログは
  実際に使う直前に出す（審査よりUXの理由。`lib/reminder.ts` が唯一の窓口）
- **年齢レーティング**: Appleの質問に「医療・治療情報」の項目がある。
  診断をしない記録アプリなので「なし」で申請し、指摘されたら調整する
- **データ収集なしの主張との整合**: 解析SDKを入れたらラベルを直す（v1では入れない）

---

## フェーズ8: リリース後

- `expo-updates` は**入れていない**（判断の記録）。理由は、効くのがJSだけの変更に限られ、
  ネイティブが絡む修正は結局審査が必要になるため。導入コスト（runtime version・channel管理・
  ロールバック検証）に対して、いまのリリース頻度では見合わない。
  **「文言1行の修正に審査2日」が実際に辛くなってから入れる**
- TODO.md **36. 500円アンロック＋プロキシ** は v1 に含めない。
  課金を足すときも `eas build --profile development` のフローをそのまま再利用する
- リリース後の最初の仕事は TODO.md の並行トラック（24〜27・需要検証）

---

## コマンド早見表

```bash
# 出荷前チェック（これが全部通ってからビルド）
npm run build:data && npm test && npm run typecheck && npx expo-doctor

# 実機確認用の開発ビルド
eas build --profile development --platform ios
eas build --profile development --platform android

# 本番ビルド → 提出
eas build --profile production --platform ios
eas build --profile production --platform android
eas submit --platform ios --latest
eas submit --platform android --latest
```
