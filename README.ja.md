# MPC で外部プラグインを使えるようにする準備（どのプラグインにも共通）

[English](README.md)

この説明書は、veltrea が作る MPC 用プラグインのすべてに共通する準備の手順です。
プラグインごとの使い方は、それぞれのプラグインのマニュアルを見てください。

この説明書では、次の 2 つの言葉を分けて使います。

- **インストール**：プラグインのフォルダを、ドライブの `VST2 Plugins` フォルダへコピーすること。プラグインごとに最初に 1 回だけ行います
- **トラックに読み込む**：MPC の画面で、トラックのプラグインの欄やインサートの欄から、プラグインを選ぶこと。プラグインを使うトラックごとに行います

準備は次の 4 つです。上から順に行います。

1. MPC の OS の版を確かめる。3.10.1 より古ければ更新する
2. MPC の設定で、外部プラグインを使えるようにする（チェックを 2 つ入れる）
3. プラグインをインストールする（フォルダを、ドライブの `VST2 Plugins` フォルダへコピーする）
4. プラグインをトラックに読み込む

## 外部プラグインは Akai のサポート対象外です。作業はこまめに保存してください

- Akai（inMusic）は、ほかの人が作ったプラグインをサポートしていません。プラグインで問題が起きても、Akai のサポートには相談できません
- プラグインは MPC のソフトの中で動きます。不具合のあるプラグインは、MPC を止めることがあります
- ライブで使う前に、家で十分に試してください

## 使える機種と使えない機種

- **使える**：MPC OS 3.10.1 以降が入る MPC のスタンドアロン機（MPC One・MPC Live・MPC X・MPC Key など）
- **使えない**：MPC Sample
- 作者が実機で確かめたのは MPC One だけです。ほかの機種は、確かめていません

## 1. MPC の OS が 3.10.1 以降かを確かめます

外部プラグインを使う設定は、MPC OS 3.10.1 から入りました。それより古い OS には、この設定がありません。

**今の版の見方**

1. 本体の **Menu** ボタンを押します。下のメニューの画面（MPC の基本のメニュー）が開きます
2. 画面の右端にある **＞** の印（赤い枠）を押します。メニューの 2 ページ目に移ります

   ![MPC のメニューの 1 ページ目。右端の ＞ の印を赤い枠で囲んである](images/menu_page1.png)

3. 2 ページ目の上の段にある **PREFERENCES**（歯車の絵）を押します

   ![MPC のメニューの 2 ページ目。上の段に PROJECT と PREFERENCES のボタンが並ぶ](images/menu.png)

4. Preferences が開くと、最初に **INFO** のタブが出ます。「MPC 3 Firmware」の下の数字が、MPC OS の版です。下の画面では 3.11.0 です

   ![Preferences の INFO のタブ。MPC 3 Firmware の下に 3.11.0 と出ている。製造番号は消してある](images/preferences_info.png)

画面の右下の **UPDATE** ボタンは、次の節の OS の更新で使います。

### 3.10.1 より古いときは、OS を更新します

更新の方法は 3 つあります。どれも Akai の公式の手順です（出どころは、この節の終わりに書きました）。

**更新の前に、必ずプロジェクトとサンプルを保存してください。** 更新の途中で電源を切らないでください。

#### 方法 A：MPC をインターネットにつないで、本体だけで更新する

いちばん手間の少ない方法です。MPC OS 2.10 以降が入っている必要があります。

- MPC One（初代）は、本体の後ろの **LAN の差し込み口** にケーブルをつなぎ、ルーターへつなぎます。初代 MPC One には Wi-Fi がありません
- MPC One+・MPC Live・MPC X・MPC Key は、Wi-Fi でもつなげます

手順：

1. **Menu** → **Preferences** を開きます
2. LAN のケーブルなら **Ethernet** のタブで、つながっている（connected）と出ているか確かめます。Wi-Fi なら **Wi-Fi** のタブでつなぎます
3. **Info** のタブを開きます
4. 画面の下の **UPDATE** を押し、**Online Update** を選びます
5. 新しい版が見つかったら、**Update Now** を押します。続けて出る **Shut Down** を押します
6. MPC が再起動して、更新が始まります。終わると、いつもの画面で起動します

#### 方法 B：USB メモリに更新のファイルを入れて更新する

1. Akai のサイトから、USB 用の更新ファイル（`.img` で終わるファイル）をダウンロードします
2. USB メモリのいちばん上（フォルダの中ではなく）に置きます。USB メモリは FAT32 か exFAT で、空のものを使うのが安全です。1GB 以上が目安です
3. パソコンから USB メモリを取り外して、MPC に差します
4. **Menu** → **Preferences** → **Info** のタブを開きます
5. **UPDATE** を押し、**USB Drive Update** を選びます
6. 確かめる窓が出たら **UPDATE** を押します。画面に「Updating Firmware」と出て、終わると再起動します

#### 方法 C：パソコンの更新用ソフトで更新する

1. Akai のサイトから、Mac 用または Windows 用の更新用ソフトをダウンロードして起動します
2. MPC とパソコンを USB のケーブルでつなぎ、MPC の電源を入れます
3. MPC で **Menu** → **Preferences** → **Info** のタブを開きます
4. **UPDATE** を押し、**Switch to Update Mode** を選びます。MPC が更新用の状態で起動し直します
5. パソコンの更新用ソフトで **Update MPC** を押します。数分かかり、終わると MPC が再起動します

更新のファイルは、[Akai の MPC のダウンロードのページ](https://www.akaipro.com/)、または inMusic Software Center（Akai のソフトをインストールするためのアプリ）から入手します。

出どころ：[Akai Pro MPC Firmware Update Walkthrough（Akai 公式サポート、英語）](https://support.akaipro.com/en/support/solutions/articles/69000816160-akai-pro-mpc-firmware-update-walkthrough)

## 2. MPC の設定で、2 つのチェックを両方入れます

**この 2 つを両方入れないと、プラグインは一覧に出てきません。** いちばん見落としやすいところです。

1. 本体の **Menu** ボタンを押し、右端の **＞** の印で 2 ページ目に移って、**PREFERENCES** を押します（上の「1.」と同じ手順です）
2. 左の欄を下へ送ると、**ENHANCEMENTS** が出てきます。これを押します

   ![Preferences の左の欄を下へ送ったところ。下から 2 番目に ENHANCEMENTS がある（赤い枠）](images/preferences_enhancements_item.png)

3. 右側に「ENHANCEMENTS (BETA)」の一覧が出ます。いちばん上の 2 つに、チェックを入れます
   - **ENABLE ENHANCEMENTS**
   - **EXTERNAL PLUGIN SUPPORT**

   ![ENHANCEMENTS (BETA) の一覧。ENABLE ENHANCEMENTS と EXTERNAL PLUGIN SUPPORT の 2 つを赤い枠で囲んである](images/enhancements.png)

- この項目が見つからないときは、OS が 3.10.1 より古い可能性があります。上の「1.」に戻って版を確かめてください
- 各項目の右の (i) を押すと、その項目の説明が出ます。EXTERNAL PLUGIN SUPPORT の説明には、次のように書かれています。外部プラグインは「VST2 Plugins」フォルダから読み込まれること。inMusic は試験もサポートもしていないこと。不具合のあるプラグインは MPC を止めることがあること。作業はこまめに保存すること

![EXTERNAL PLUGIN SUPPORT の (i) の説明の窓](images/info_external_plugin_support.png)

### ほかの項目は、入れなくてもプラグインは動きます

プラグインに必要なのは、上の 2 つだけです。ほかの項目は、必要なものだけ入れてください。
説明は、MPC の (i) の窓に書かれている内容をまとめたものです。

- **SCREENSHOTS**：画面を PNG の画像として保存できるようになります。4 つのバンクのボタン（A・B・C・D）を同時に押すと保存されます。Shift を押しながら押すと、保存するフォルダを選べます
- **UNLIMITED AUDIO/PLUGIN TRACKS**：オーディオのトラックとプラグインのトラックの、それぞれの数の上限を外します。全体のトラック数の上限は残ります。数を増やしすぎると、音が途切れたり、MPC が止まったりします。この項目をオフにしてから、上限より多いトラックのプロジェクトを開くと、多い分のトラックは無くなります
- **UNLIMITED PLUGIN INSTANCES**：同じシンセやエフェクトを同時にいくつ使えるかの上限を外します。使いすぎると、音が途切れたり、MPC が止まったりします
- **ADVANCED AUDIO SETTINGS**：Preferences の Audio のタブに、バッファーの大きさ（音が出るまでの遅れに関わる設定）と、遅れの補正の設定を足します。表示されるのは、MPC を再起動したあとです
- **REMOTE SCREEN**：MPC の画面を、パソコンの Remote Screen Viewer（Akai のアプリ）で見たり、マウスやキーボードで操作したりできるようにします。オンにしたときにパスワードが作られます。画像は暗号化されないので、信頼できるネットワークだけで使ってください
- **NETWORK SMB FILE SHARE**：MPC のドライブを、ネットワークからパソコンで開けるようにします。ケーブルをつながずにファイルをコピーできます。パスワードを外すと、同じネットワークの誰でもファイルを消せます。家のネットワークだけで使い、終わったらオフにしてください
- **DEVELOPER PANEL**：開発する人のための機能です。MPC の中のシステムを直接操作でき、使い方を誤ると MPC が起動しなくなることがあります。プラグインを使うだけなら、入れないでください
- **UNVERIFIED CONTROLLER SCRIPTS**：inMusic が検証していないコントローラーのスクリプト（外付けの機器を MPC で使うための設定ファイル）を読み込めるようにします。信頼できる出どころのものだけを使ってください
- **LAUNCHERS**・**MOUSE POINTER**：この 2 つの説明は、まだ撮っていません

## 3. プラグインをインストールするには、フォルダをドライブの `VST2 Plugins` フォルダへコピーします

1. プラグインの zip をパソコンで展開します
2. 中にある `<作者名> - VST - <プラグイン名>` という名前のフォルダを探します（例：`veltrea - VST - Khaki Synth`）
3. MPC のドライブをパソコンにつなぎます。ドライブは SD カード・USB メモリ・MPC の内蔵ドライブのどれでも構いません
4. ドライブのいちばん上に `VST2 Plugins` というフォルダを作ります。もうあれば、それを使います
5. 2. のフォルダを、`VST2 Plugins` の中へそのままコピーします

```
（ドライブのいちばん上）
└ VST2 Plugins
   ├ veltrea - VST - Khaki Synth
   │  ├ plugin.json
   │  ├ version.xml
   │  └ VST
   └ （ほかのプラグインのフォルダも、ここに並べる）
```

**まちがえやすいところ**

- `VST2 Plugins` の綴りは正確にしてください。空白が 1 つ入ります。`VST2Plugins` や `VST Plugins` では読まれません
- プラグインのフォルダの名前は変えないでください。MPC はこの名前でプラグインを探します
- フォルダを二重にしないでください。`VST2 Plugins/veltrea - VST - Khaki Synth/veltrea - VST - Khaki Synth/` のようになると読まれません。`plugin.json` が `VST2 Plugins/<プラグインのフォルダ>/` のすぐ下にあれば正しい形です

MPC の画面では、内蔵ドライブは「User」、SD カードや USB メモリはそのカードやメモリの名前で出ます。下の画面の左の欄で、「User」が内蔵ドライブ、「mpc-one-sd」が SD カードです。

![MPC の Load の画面。左の欄に User と mpc-one-sd が並ぶ](images/drives.png)

## 4. プラグインをトラックに読み込むには、トラックミキサーでトラックの名前をダブルタップし、PLUGIN の欄で選びます

初めて使う人には、トラックミキサーから読み込む方法がいちばん分かりやすいと思います。

**先にプロジェクト（曲のデータ）を開いておいてください。** プロジェクトが開いていないと、トラックミキサーを開いてもトラックを編集できません。

- 今あるプロジェクトでプラグインを使いたいときは、先にそのプロジェクトを開きます
- 新しく始めるときは、メニューの 1 ページ目の右下にある **NEW PROJECT** で作ります（下の手順 2 の画像の右下にあります）

1. ドライブを MPC に差します。プラグインが出てこないときは、MPC を再起動します
2. 本体の **Menu** ボタンを押し、**TRACK MIXER** を押します

   ![メニューの画面。TRACK MIXER を赤い枠で囲んである](images/menu_track_mixer.png)

3. トラックミキサーが開きます。プラグインを読み込むトラックの名前の所（下の画面では 4 番の「Plugin 001」。白い枠）をダブルタップします。楽器のプラグインは、プラグインのトラックに読み込みます

   ![トラックミキサー。4 番のトラック Plugin 001 の名前の所を白い枠で囲んである](images/track_mixer.png)

4. **TRACK SETTINGS**（トラックの設定）の窓が開きます。**Plugin Settings** の下の **PLUGIN** の欄を押すと、欄に赤い枠が付きます。この欄をダブルタップします

   ![TRACK SETTINGS の窓。Plugin Settings の下の PLUGIN の欄に赤い枠が付いている](images/track_settings.png)

5. プラグインの一覧が開きます。**External Plugins** を開くと、作者の名前ごとにプラグインが並んでいます。使うプラグインを選び、**SELECT** を押します

   ![トラックミキサーから開いたプラグインの一覧。External Plugins → veltrea の中で Khaki Synth が選ばれ、右下の SELECT が押されて明るくなっている](images/track_mixer_plugin_list.png)

6. SELECT を押すと、プラグインがトラックに読み込まれ、トラックミキサーの画面に戻ります。戻るのは、TRACK SETTINGS を開く前に選んでいたタブです。VOLUME を選んでいたなら VOLUME の画面に、SENDS なら SENDS の画面に、EFFECTS なら EFFECTS の画面に戻ります。下の画面は、EFFECTS のタブから操作したときのものです

   ![SELECT を押したあとのトラックミキサー。下のタブは EFFECTS が選ばれている](images/track_mixer_after_select.png)

エフェクトのプラグインは、トラックのインサート（トラックにエフェクトをかける欄）に読み込みます。同じ **External Plugins** の中から選びます。

### Track View からも、楽器のプラグインを読み込めます

1. Track View でトラックを選び、プラグインの欄をダブルタップします。下の画面では、4 番目のトラックのプラグインの欄に「Khaki Synth」と出ています

   ![Track View。4 番目のトラックのプラグインの欄に Khaki Synth が出ている](images/track_view.png)

2. プラグインの一覧が開きます。**External Plugins** の中から使うプラグインを選んで **SELECT** を押します

   ![プラグインの一覧。External Plugins → veltrea の中に、Acid Line・FM Bank Player・FM Chip・Khaki Synth が並ぶ](images/plugin_list.png)

## プラグインが出てこないときに確かめること

上から順に確かめてください。

1. MPC の OS は 3.10.1 以降か（Preferences → Info）
2. ENHANCEMENTS の 2 つのチェックが、両方オンになっているか
3. `VST2 Plugins` の綴りは正しいか。ドライブのいちばん上にあるか
4. プラグインのフォルダが二重になっていないか
5. ドライブを差したあとに、MPC を再起動したか

## プラグインをアンインストールするには、そのプラグインのフォルダを消します。MPC が止まるときも同じです

- `VST2 Plugins` の中の、そのプラグインのフォルダを消します
- そのプラグインを使っていたプロジェクトは開けます。ただし、そのプラグインの音は出なくなります
- MPC が止まる、起動するたびに止まる、といったときも、プラグインのフォルダを消してから MPC を再起動してください
