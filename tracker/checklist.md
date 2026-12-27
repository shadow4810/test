# Claude セッション進捗チェックリスト

最終確認: 2026-12-27 06:00 UTC
区分はセッション名の頭の絵文字で表示（🟥 / 🟧 / 🟦 / ✅）。✅ は仕事全体が終わったものだけ

## ⏰ 期限が近いもの
- [ ] 11/25 EDU00001 の修了予定 ／ 18本中11本が修了。残り6本は間に合わない見込み（M08 の S2 は期限切れ）。修了予定を延ばすか残りの進め方を決める（受講状況セッションは11/8にアーカイブ済み） ／ https://claude.ai/code/session_01CYJnVurKNhrYNxhR4zx29W
- [ ] 11/9 EDU00001 の M09 実践（PT など）／ 割り付け案はチェックリストに反映済み。当日実施し、終わったら結果を「M09実践形式まとめ」に伝える ／ https://claude.ai/code/session_01CYJnVugiBUHase4M39htmJ

## 🟥 判断待ち
- [ ] SDF-CAM 窓口 ／ あなたの返答待ちで止まっている（質問は12/27 05:00 UTCに出た。内容はここからは見えない）。開いて質問に答える。以前の依頼も残っている可能性あり：削り残り部加工のNC、工具の径とR、設定画面のスクショを SampleSTL/_raw/in/hypermill_corner_nc/ に入れ、TEST04B の確認結果とあわせて伝える（実施済みか未確認）。14:35 UTCに質問を出した記録があるが、要約に内容がなく未確認（開いたときに質問が残っていないか見る）。v0.2.1の検証は15時ごろまで延びる見込み。朝8:53に絵と質問が届く予定（いずれも時間帯不明）。溝加工と工具上げ回数、削り残し改善版の試作を開始、結果は12/27午前の見込み（時間帯不明）。TEST02の検査2本はメモリ上限で止まり、分割して流し直し中。導入手順書はつまずき30件（大7）が未修正と報告済み。12/27に使用量の集計報告、12/29朝に三叉路の絵が届く予定。9件をまとめたPDFの第1冊目が送付済みで、図は次の更新で修正予定。111モデルの球の凹みの洗い出しが完了し、自作モデルで試験予定。隅取りのまとめを最新の決定に更新済み。切る向きと溝の壁について、このあと確認が来る予定 ／ https://claude.ai/code/session_01CYJnVtwPhU118zZsjAZthf
- [ ] EDU00002実施記録 ／ overview §7.4への追記と台本などのコミット（127dd60）は済んだ。OJT2026への申し送りが要るか決め、M06とM07をどう進めるか伝える ／ https://claude.ai/code/session_01CYJnVr7BDv593UeaZZsLpz
- [ ] EDU00002準備 ／ M00〜M05 の抜粋時間割を1ファイルで受け取った（リポジトリには未保存）。内容を確認し、旧一体版 script_short_course_m00_m07.md をどうするか決める（M06〜M07 は未着手） ／ https://claude.ai/code/session_01CYJnVuo7eUV5paETemqMBq
- [ ] DED造形のスパッタ過多不具合 ／ 提示された条件案（1.6mm: LPC 1000→550W、目標面積2500、IPTC (250,900,300) 毎層／薄壁は 3mm・1.6mm 案）と試し手順を見て、試すか決める（調査メモ §5.1/5.2 は未コミット） ／ https://claude.ai/code/session_01CYJnVrhM3Z3WA1AiuVJei2
- [ ] 放電加工たわみ計算ツール ／ 深さ方向の削りすぎは電極の傾きでは説明できないと分かった（7枚目の「合わない」はそのまま）。pptx（1枚目修正済み）の表示を確認し、原因をどう追うか決める ／ https://claude.ai/code/session_01CYJnVr5dxXHPjrhgdxLwNL
- [ ] 20261116 測定データ ／ 電極長手は139.6mmで摩耗なし。壁の段は電極形状ではなく加工時の動きか放電状態が原因と判断（docs/data_reference_20261116.md 7章）。この結論を確認し、次に動き・放電状態を調べるか決める ／ https://claude.ai/code/session_01CYJnVsVKGNyMEDywm8se3j
- [ ] 実運用時のルールぎめ ／ 判定スクリプト src/edm_squeeze/screen.py が完成。DA4007 は仮定値の試算で NG（最大189N、たわみ196µm）。仮定値を実値に置き換えるか、ジャーナル用の確認事項4点に進むかを決める ／ https://claude.ai/code/session_01CYJnVsMuHRz5kc29K37fiX
- [ ] Zジャンプの時のたわみについて理解を深める ／ 「ロッドは図心ではなく力の作用線上に付ける」と説明があった。電極ごとに作用線を求めてたわみを再計算するよう進めるか決める ／ https://claude.ai/code/session_01CYJnVtRFE2RnHY7YmwuT2p
- [ ] 不具合考察 ／ 0.5ms刻みの座標データからジャンプ速度・加減速・揺動の形を読めるが、電極のたわみは直接出ず、放電の有無には極間電圧などの信号が要る、と回答あり。座標データで解析を進めるか、電圧信号も用意するかを決める ／ https://claude.ai/code/session_01CYJnVqPAd7uoRJW45Ew8gi
- [ ] バイメタル ／ 未コミットだった3件をコミットして保存中。依頼書は依頼先が決まるのを待っている：依頼先は材技かキグチかを答える ／ https://claude.ai/code/session_01CYJnVtzzF23mHpSAowznjm
- [ ] DAM-M17 材料技術分析 ／ 材技への依頼文ができた（A案を推奨）。今日送ってよいか決める。送る前に、相手が知らない前提が書かれていないか最終確認する ／ https://claude.ai/code/session_01CYJnVqjRHudNee37DEh26Q
- [ ] 回転曲げ疲労試験片 ／ 11/8 の 07:26 にも返答があったが、要約がない。前回は回転曲げ（I-6）での開始を推奨し、GLレビュー後に計画v3へ進む段階だった。開いて内容を確認し、次の指示を出す ／ https://claude.ai/code/session_01CYJnVudJnh8hmT4RChEtGa
- [ ] M10実践形式まとめ（旧 EDU00001 厚膜コーティングテスト） ／ M10 試行（11/4 CAM 約2h、講師立会い）は記録済み。追加の評価項目の提案に対し4点答える：①造形品は実使用品か、断面を採ってよいか ②DED_QMS 報告書の対象か ③ビッカース硬さ計はあるか ④仮のチェックリスト・予測表を今日作ってよいか ／ https://claude.ai/code/session_01CYJnVsNx3SMVoQsxYcdM6m
- [ ] M08実践形式まとめ ／ 進める順番の案が出た：①日程ずれの記録 ②講義進行資料 script_m08 の作成（期限超過）③S2 の実施と記録 ④押印 PDF の SharePoint 格納確認。この順で着手してよいか指示する ／ https://claude.ai/code/session_01CYJnVqu5iYU5Hbdrw9RY64

## 🟧 手作業
- [ ] FLOP 相談役 ／ 端末停止の通知をGoogleで設定し、メールが届いたら知らせる（済んだか未確認）。公式の送金待ちで、自動の問い合わせを続けている ／ https://claude.ai/code/session_01CYJnVqQuojcRw5VYqMyZGz
- [ ] SDF-CAM 相談役 ／ 1/5以降、VERICUT設定とV56iパラメータを確認する。使用量のリセット（月曜）の後に、再集計を見て、相談役のモデルを Fable に戻すか Opus のままにするか決める（試作CR2-dをクラウドで計算中、13時半ごろ見込み、時間帯不明。小さい工具の扱いの相談は済んだか未確認） ／ https://claude.ai/code/session_01CYJnVrhTW4ALmZm1ccocFj
- [ ] SDF-CAM 完了報告 ／ 実機で使う前に、02_説明/v0.2.0 を見てNCの始まりの行を確認する。v0.2.0は治具への当たりを見落とすことがある（「検証」の報告、v0.2.3で修正予定）ので、治具との当たりは別の方法でも確かめる。試用の結果があれば伝える。「窓口」から図と文の修正3点を受け取り、次の追加時にまとめて直す予定。v1.1.0のリリースノート下書きに名前欄の予定を追記済み。手順書と見る点はDriveに反映済みで、「開発」の返事待ち。隅取りの要望と決定（v1.2.0）を2ページにまとめ済みで、未対応1件（半球の凹みの完了条件）と食い違い2件は「窓口」から質問が来る予定 ／ https://claude.ai/code/session_01CYJnVqonxXmYUoDvZEDn9m
- [ ] nx_custom_toolpath ／ NXで手順1〜4を実行し、_toolpath_probe_out フォルダを送る（旧 NXCAMオペレーションについて の続きとみられる） ／ https://claude.ai/code/session_01CYJnVu6VeK3E7afrJAkjWz
- [ ] 作業1 開始準備 ／ （ded-cam）案内された手順で、ローカルで起動し、設定を埋め、試験片で測って結果を伝える ／ https://claude.ai/code/session_01CYJnVuTaQRvtJEHxbci2Tk
- [ ] リモートでCopilot操作 ／ チャットの読み取りと要約は完了。aaaa.vbとbbbb.vbはMicrosoftのサインインで止まったので、Copilotの画面から自分でダウンロードする ／ https://claude.ai/code/session_01CYJnVudUiGnto6nDc3dBFY
- [ ] バイメタル造形CAM自動化 ／ NX実機で dry_run のまま1回実行し、LAY03〜LAY16 と Cu 14個になるか確かめる。合っていれば dry_run を false にして本実行 ／ https://claude.ai/code/session_012fSWKeX93eEYPqMjqC6evx
- [ ] DRM付きPDF翻訳方法 ／ 推奨のA案（ページ画像を直接読む）を試すため、PDFの5〜10ページ分のスクリーンショットを用意して渡す ／ https://claude.ai/code/session_01CYJnVtcZ88E9UCnPYEQZGj
- [ ] エージェント構築 ／ 4枚の画像のコーナ部摩耗幅を顕微鏡で測って送る（Copilotでのラジアス構図測定は確認済み） ／ https://claude.ai/code/session_01CYJnVs7GTusDmomLm1YC2v
- [ ] Winroof形状特徴から欠陥分類エージェント構築 ／ 残りの試験1・2・4を実施して結果を貼る。feedback-logger.zipはDrive版を使う ／ https://claude.ai/code/session_01CYJnVq8cHEaQ3Q4DsR56gU
- [ ] EDU00001実施記録 ／ 点数を M14 90点・M15 100点に直し、進捗ファイル3か所を修正中。修正が終わったら内容を確認し、11/27 追記分の SharePoint デプロイも行う ／ https://claude.ai/code/session_01CYJnVrwwPTJTbFP6i3jHZu
- [ ] CAMエージェント構築 ／ Drive に保存された比較図4枚（COMP・AREA・ED_END・ED_START）を確認する。STL単体では ED_END の隅Rを3.3と過小評価（設計値6.5）、STEP併用なら一致 ／ https://claude.ai/code/session_01CYJnVsMhssa41wkKXGWYMN
- [ ] Copilot環境改善 ／ doc-review-kit.zip を作り直した（用語の指摘は Linter の結果だけ、MUST が0件なら「配布可（WANT n件）」と判定）。Copilot で改善ログを登録し、ZIP を差し替えて、もう一度レビューして確かめる ／ https://claude.ai/code/session_01CYJnVt5xMzd8pvaqQEtia4
- [ ] FLOP20260930 ／ セッションが以前のメッセージで示したコマンドを実行する ／ https://claude.ai/code/session_01CYJnVsHcZh7y7pvtFkyFbJ
- [ ] モアレ3D形状測定による欠陥観察 ／ 次の3つを行う：①依頼書の空欄（両品の材料・造形条件・切削取り代、モアレ装置名）を埋める ②材技に3点（装置の原理と分解能、凹みのしきい値、10〜20µm の割れの見え方）を確認する ③WinROOF 担当に、040235 と同じしきい値で8枚を処理できるか問い合わせる ／ https://claude.ai/code/session_01CYJnVtWfewxTeYgV1FFRdR
- [ ] M09実践形式まとめ ／ 11/9 の割り付け案と再造形での補完計画をチェックリスト §6 に追加し、progress §7 に順序変更を記録済み。11/9 に PT などを実施し、終わったら結果をセッションに伝える ／ https://claude.ai/code/session_01CYJnVugiBUHase4M39htmJ
- [ ] M14 学習目標と確認テスト ／ 1時間版の講義台本が届いた（確認テストとの整合とtodo更新はセッション側で作業中）。台本を確認し、GL提出文の【】を埋めて送る ／ https://claude.ai/code/session_01CYJnVurHQANEfMxrWC9AZ5
- [ ] M15教材作成 ／ 教材 PDF（v1.0.0）・講義台本・GL 提出文の下書きが届いた。提出文の宛名・署名・SharePoint リンク・期限を埋めて GL に送る ／ https://claude.ai/code/session_01CYJnVt7JjKeDRY242ZM8Q7
- [ ] Lasertec65 資料の自動参照 ／ 資料を _inbox/ に入れて「取り込んで」と頼めば、仕分け・重複除去・目次追記まで Claude が行う。資料を _inbox/ に入れて依頼する（削除は手動） ／ https://claude.ai/code/session_01CYJnVsKKzkipJPLEnaJQBT

## 🟦 外部待ち
- [ ] FLOPテストネット ／ 7silverを追加して支払いループを再開。1本目の決済を照合する予定。あなたの作業なし。週次まとめ次回 12/27 10:07 JST ／ https://claude.ai/code/session_01CYJnVt1RWxcQMFz8h3nQjd
- [ ] SDF-CAM 判断 ／ 三叉路の重なりを解消し、坂の隅モデルを測り直し中。削り残しを調査中。半球の凹みの検出に確認2件を追加し、削り方の試験を13個で実施へ。溝の試作を今日流し、切る向きの比較を今夕出す予定（時間帯不明）。21:08 UTCに質問を出した記録があるが、要約に質問はない。新版の差分は問題なしと報告。申請書の書き漏れは後日「窓口」で確認の予定。リブ溝の直し（加工時間の延び1.9%）をv0.2.2に採用。検証と試作3件の結果待ち。当たった点を外す直しは、前の報告で残り14組を検証中。版を入れ替えた後に古い計算が残る不具合を確認し、v0.2.3の冒頭で修正予定。シャンク干渉の重なり0を確認。STLの面の分け方の違いで隅取りが1本増えるため、判定規則を自作モデルで測定中。壁に触れるつなぎの動きは715本から0本に減少。中仕上げで下りになる5か所をv0.2.2で調査中。隅取りの試作は12/27朝に報告予定（時間帯不明）。あなたの作業なし（φ2の工具で約2mmを一度に削る行がv0.2.0からあるとの報告あり。実機で使う前は注意） ／ https://claude.ai/code/session_01CYJnVu7wT8XBki8nH4mvD9
- [ ] SDF-CAM 開発 ／ 12/27 05:27 UTCに更新あり、実行中。報告の要約がなく、内容は未確認。あなたの作業は確認できていない ／ https://claude.ai/code/session_01CYJnVt3SZWP8K6VmwWecwF
- [ ] SDF-CAM データ整備 ／ 組選択画面のシンプル案の見本4枚を SampleSTL/_raw/check/combo_simple/ に作成済み。凹みの一覧を作成し窓口へ報告済み。導入手順書の点検結果30件を窓口へ送付済み。v0.2.1の合格を待ってXMLに追記する。あなたの作業なし ／ https://claude.ai/code/session_01CYJnVqLRvK78oHoWG35RGt
- [ ] SDF-CAM 検証 ／ v0.2.1の検証を継続中で、部品Eは全NCが一致し、部品Bの計算を継続中（完了見込みは16〜19時、時間帯不明。合否は未定）。TEST02はメモリ不足で止まったため再検査中（計算枠は12/27昼まで、時間帯不明）。v0.2.0は治具8組で治具への当たりを検出できず、v0.2.3で修正予定。実機での再起動確認は未実施。あなたの作業なし ／ https://claude.ai/code/session_01CYJnVuWdxapvEGny3EuhhJ
- [ ] SDF-CAM 調査 ／ 検証計算の完了待ちで、完了後にJ-PlatPatで権利を確認する。傾いた溝は一方向で削る方針に決定し、特許資料に2件追記済み。次はv1.1.0配布前の特許比較で、時期は「判断」が知らせる。あなたの作業なし ／ https://claude.ai/code/session_01CYJnVsZfxmoZyHPV49YADs
- [ ] EPXgen予備 ／ （アーカイブ済みの同名セッションを引き継いだ新しいセッション）以前は外部待ちに分類していた。まだ新しい報告はない。相手からの回答を待つ ／ https://claude.ai/code/session_01CYJnVtoPyzhGyXoPg1Ufst

## ✅ 完了
- [x] M05めも ／ A-003はコミット127dd60に含まれ済みで、残りの作業なし ／ https://claude.ai/code/session_01CYJnVtviGdF5vdGCZLEoJF
- [x] キグチの試験結果におけるCu-10Al降伏応力 ／ Cu-10Al の硬さは HV0.5 で A条件 177HV・C条件 173HV と回答済み（HRB は換算の参考値、比較には HV0.5 を使う）。要対応なし ／ https://claude.ai/code/session_01CYJnVu3nutyZjEwgjtWqMW
- [x] SDF-CAM 御用聞き（終了） ／ 9件を判断へ引き継ぎ済み、自身の仕事は完了 ／ https://claude.ai/code/session_01CYJnVq7LNs7Eo7kZefpexh
