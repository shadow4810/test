# Claude セッション進捗チェックリスト

最終確認: 2026-12-03 10:00 UTC
区分はセッション名の頭の絵文字で表示（🟥 / 🟧 / 🟦 / ✅）。✅ は仕事全体が終わったものだけ

## ⏰ 期限が近いもの
- [ ] 11/25 EDU00001 の修了予定 ／ 18本中11本が修了。残り6本は間に合わない見込み（M08 の S2 は期限切れ）。修了予定を延ばすか残りの進め方を決める（受講状況セッションは11/8にアーカイブ済み） ／ https://claude.ai/code/session_01CYJnVurKNhrYNxhR4zx29W
- [ ] 11/9 EDU00001 の M09 実践（PT など）／ 割り付け案はチェックリストに反映済み。当日実施し、終わったら結果を「M09実践形式まとめ」に伝える ／ https://claude.ai/code/session_01CYJnVugiBUHase4M39htmJ

## 🟥 判断待ち
- [ ] M14 学習目標と確認テスト ／ 2時間版に作り直す計画が出た。この計画で進めてよいか答える（特に演習②を自習課題にする点と、§4.3.3 の硬さを残す点）。あわせて材料技術部とプロセス技術部の保有設備ページ（SharePoint）の URL を渡す ／ https://claude.ai/code/session_01CYJnVurHQANEfMxrWC9AZ5
- [ ] M15教材作成 ／ （アーカイブから戻した）spec・本文・確認テスト10問の v0.1 下書きができた（未コミット）。確認し、未決事項3件に答える ／ https://claude.ai/code/session_01CYJnVt7JjKeDRY242ZM8Q7
- [ ] 自動電極設計 ／ 既存の資産を調べ、機能を6つに分けて棚卸しした（spec_electrode_design_inventory.md、コミット済み）。入力は形状ソリッドと範囲シートに電極ごとの項目を加える案、言語は Python、形はブーリアン方式がおすすめ。この方針で進めてよいか決める ／ https://claude.ai/code/session_01CYJnVrdtgz4eVw8D5nudK5
- [ ] 開始高さ自動設定ツール ／ 仕様書を書く前の質問5つに答える（POS_Z_n の式とのつなぎ方、逃げ量は何 mm か、前加工面の扱いは安全側か滑らかか、ワーク以外に治具やクランプも確認するか など） ／ https://claude.ai/code/session_01CYJnVrAqFFo1MkhPYXvBRG
- [ ] EDU00002実施記録 ／ 講義進行資料 script_short_course_m00_m07.md が v0.4 に更新された（M04 §5 を追加、気孔の説明を追加、柱状晶の誤りを修正）。内容を確認する。M04・M05 は 12/11 に変更済みで、M06 の進行ガイドは 12/11 までに必要なので作るよう指示する ／ https://claude.ai/code/session_01CYJnVr7BDv593UeaZZsLpz
- [ ] エージェント構築 ／ 摩耗幅を画像から測るエージェントは作れると回答あり（VB・VBmax の算出と境界の重ね表示ができる。精度は撮影条件しだい）。進めるか決め、進めるなら実画像5〜10枚と手で測った VB 値を用意する。kit をどれにするか（spc・msa・tolstack など）もまだ決めていない ／ https://claude.ai/code/session_01CYJnVs7GTusDmomLm1YC2v
- [ ] EDU00002準備 ／ M00〜M05 の抜粋時間割を1ファイルで受け取った（リポジトリには未保存）。内容を確認し、旧一体版 script_short_course_m00_m07.md をどうするか決める（M06〜M07 は未着手） ／ https://claude.ai/code/session_01CYJnVuo7eUV5paETemqMBq
- [ ] DED造形のスパッタ過多不具合 ／ 提示された条件案（1.6mm: LPC 1000→550W、目標面積2500、IPTC (250,900,300) 毎層／薄壁は 3mm・1.6mm 案）と試し手順を見て、試すか決める（調査メモ §5.1/5.2 は未コミット） ／ https://claude.ai/code/session_01CYJnVrhM3Z3WA1AiuVJei2
- [ ] 放電加工たわみ計算ツール ／ 深さ方向の削りすぎは電極の傾きでは説明できないと分かった（7枚目の「合わない」はそのまま）。pptx（1枚目修正済み）の表示を確認し、原因をどう追うか決める ／ https://claude.ai/code/session_01CYJnVr5dxXHPjrhgdxLwNL
- [ ] 20261116 測定データ ／ 電極長手は139.6mmで摩耗なし。壁の段は電極形状ではなく加工時の動きか放電状態が原因と判断（docs/data_reference_20261116.md 7章）。この結論を確認し、次に動き・放電状態を調べるか決める ／ https://claude.ai/code/session_01CYJnVsVKGNyMEDywm8se3j
- [ ] 実運用時のルールぎめ ／ 判定スクリプト src/edm_squeeze/screen.py が完成。DA4007 は仮定値の試算で NG（最大189N、たわみ196µm）。仮定値を実値に置き換えるか、ジャーナル用の確認事項4点に進むかを決める ／ https://claude.ai/code/session_01CYJnVsMuHRz5kc29K37fiX
- [ ] Zジャンプの時のたわみについて理解を深める ／ 「ロッドは図心ではなく力の作用線上に付ける」と説明があった。電極ごとに作用線を求めてたわみを再計算するよう進めるか決める ／ https://claude.ai/code/session_01CYJnVtRFE2RnHY7YmwuT2p
- [ ] 不具合考察 ／ 0.5ms刻みの座標データからジャンプ速度・加減速・揺動の形を読めるが、電極のたわみは直接出ず、放電の有無には極間電圧などの信号が要る、と回答あり。座標データで解析を進めるか、電圧信号も用意するかを決める ／ https://claude.ai/code/session_01CYJnVqPAd7uoRJW45Ew8gi
- [ ] ノズル閉塞を防ぐ休止条件の検証 ／ （新しいセッション）作られたばかりで、まだ報告がない。開いて内容を確認し、次の指示を出す ／ https://claude.ai/code/session_01SVgbt7VeVyvk4xwFRoSeMe
- [ ] M09教材作成 ／ 草案 v0.1 の PDF（10/7 送付）を確認し、4点について返す：①S2 の時間配分 ②NC の一時停止の手順 ③§4.2.3 の言い回し ④そのほか気になる点 ／ https://claude.ai/code/session_013hd3EPjADEmujSjZePLGam
- [ ] M13講師メモ ／ EDU00001 M13第1期修了を記録済み（実技9/9、Forms 90/100）。変更はまだコミットされていないので、コミットするよう指示する ／ https://claude.ai/code/session_01G7qbF8WDGPVjYBcqwzYuqW
- [ ] バイメタル ／ 未コミットだった3件をコミットして保存中。依頼書は依頼先が決まるのを待っている：依頼先は材技かキグチかを答える ／ https://claude.ai/code/session_01CYJnVtzzF23mHpSAowznjm
- [ ] DAM-M17 材料技術分析 ／ 材技への依頼文ができた（A案を推奨）。今日送ってよいか決める。送る前に、相手が知らない前提が書かれていないか最終確認する ／ https://claude.ai/code/session_01CYJnVqjRHudNee37DEh26Q
- [ ] 回転曲げ疲労試験片 ／ 11/8 の 07:26 にも返答があったが、要約がない。前回は回転曲げ（I-6）での開始を推奨し、GLレビュー後に計画v3へ進む段階だった。開いて内容を確認し、次の指示を出す ／ https://claude.ai/code/session_01CYJnVudJnh8hmT4RChEtGa
- [ ] M10実践形式まとめ（旧 EDU00001 厚膜コーティングテスト） ／ M10 試行（11/4 CAM 約2h、講師立会い）は記録済み。追加の評価項目の提案に対し4点答える：①造形品は実使用品か、断面を採ってよいか ②DED_QMS 報告書の対象か ③ビッカース硬さ計はあるか ④仮のチェックリスト・予測表を今日作ってよいか ／ https://claude.ai/code/session_01CYJnVsNx3SMVoQsxYcdM6m
- [ ] M08実践形式まとめ ／ 進める順番の案が出た：①日程ずれの記録 ②講義進行資料 script_m08 の作成（期限超過）③S2 の実施と記録 ④押印 PDF の SharePoint 格納確認。この順で着手してよいか指示する ／ https://claude.ai/code/session_01CYJnVqu5iYU5Hbdrw9RY64

## 🟧 手作業
- [ ] Winroof形状特徴から欠陥分類エージェント構築 ／ 事前確認の文書（docs/winroof-kit_事前確認.md）が届いた。確認 A-1・A-2・B を新しいチャットで行い、文書末尾の記録欄に結果を書いて送る ／ https://claude.ai/code/session_01CYJnVq8cHEaQ3Q4DsR56gU
- [ ] EDU00001実施記録 ／ （アーカイブ済みの同名セッションを引き継いだ新しいセッション）worklog の粉末作業ログに 11/27 ホッパ2簡易清掃を追記して検証済み。SharePoint へのデプロイがまだなので行う ／ https://claude.ai/code/session_01CYJnVrwwPTJTbFP6i3jHZu
- [ ] EPX_generator開発 ／ （アーカイブ済みの同名セッションを引き継いだ新しいセッション）半角英数字の名前で作り直した zip（9ファイル）を受け取り、現場で使って確かめる ／ https://claude.ai/code/session_01CYJnVsKvTzDs3p8Uw2odVA
- [ ] 開発ツール作成 ／ （アーカイブ済みの同名セッションを引き継いだ新しいセッション）edm_detail_info を電極名順に並べ替え、SPEC 4.7・TESTPLAN 7.6 に改定、104件のテストは通過。USB への同期と NX 実機での確認を行う ／ https://claude.ai/code/session_01CYJnVsjq9QEQYcbkSFsBNL
- [ ] 入力UIツール作成 ／ （アーカイブ済みの同名セッションを引き継いだ新しいセッション）SPEC 4.7・TESTPLAN 7.6 への改定で入力ツールに影響がないことは確認済み。残っている手作業を確認する ／ https://claude.ai/code/session_01CYJnVtbQRExU3eKpVAsWsm
- [ ] EPXeditor開発 ／ v3.8 が ZIP で届いた。斜め放電で X・Y・Z に振り分ける方法と符号の向きは、牧野に確認済みとして仕様書に記録された。Hyper i の実機で HOLE03 を使って確かめる ／ https://claude.ai/code/session_01CYJnVtiw7DdKU1y9Fhiv4U
- [ ] CAMエージェント構築 ／ Drive に保存された比較図4枚（COMP・AREA・ED_END・ED_START）を確認する。STL単体では ED_END の隅Rを3.3と過小評価（設計値6.5）、STEP併用なら一致 ／ https://claude.ai/code/session_01CYJnVsMhssa41wkKXGWYMN
- [ ] Perpdex残高付きウォレットポートフォリオ ／ サーバー起動済み。http://localhost:8080/ で表示を確認する（17の取得元すべて最新値を取得済み） ／ https://claude.ai/code/session_01CYJnVrqZfCJo69P5GkJ7CJ
- [ ] Copilot環境改善 ／ doc-review-kit.zip を作り直した（用語の指摘は Linter の結果だけ、MUST が0件なら「配布可（WANT n件）」と判定）。Copilot で改善ログを登録し、ZIP を差し替えて、もう一度レビューして確かめる ／ https://claude.ai/code/session_01CYJnVt5xMzd8pvaqQEtia4
- [ ] FLOP20260930 ／ セッションが以前のメッセージで示したコマンドを実行する ／ https://claude.ai/code/session_01CYJnVsHcZh7y7pvtFkyFbJ
- [ ] SFWローラの修理・高寿命化 ／ 肉盛り層の詳細を見るため、NiBas 776 W40 の PDF を themes/machine_materials/references/ に置く。あわせて、試験計画スライド v6 の確認と、Höganäs 粉末の入手先のヘガネスジャパン（048-583-5561 か iProS のフォーム）への問い合わせ ／ https://claude.ai/code/session_01VhcnY2XVmxoGGmjiRfGqa3
- [ ] 電極prt一括エクスポート開発 ／ 多層対応の electrode_export.py は USB で確認済み。NX 実機で多層アセンブリ（レイヤー200＋201）の試験を行い、結果を zip にしてセッションに渡す ／ https://claude.ai/code/session_01PN8DUjPuBCKfHo3QgLGcRA
- [ ] モアレ3D形状測定による欠陥観察 ／ 次の3つを行う：①依頼書の空欄（両品の材料・造形条件・切削取り代、モアレ装置名）を埋める ②材技に3点（装置の原理と分解能、凹みのしきい値、10〜20µm の割れの見え方）を確認する ③WinROOF 担当に、040235 と同じしきい値で8枚を処理できるか問い合わせる ／ https://claude.ai/code/session_01CYJnVtWfewxTeYgV1FFRdR
- [ ] M09実践形式まとめ ／ 11/9 の割り付け案と再造形での補完計画をチェックリスト §6 に追加し、progress §7 に順序変更を記録済み。11/9 に PT などを実施し、終わったら結果をセッションに伝える ／ https://claude.ai/code/session_01CYJnVugiBUHase4M39htmJ

## 🟦 外部待ち
- [ ] フォルダ整理 ／ 古い export と vent のフォルダを ~/work/old/ に移し、ダッシュボードの変更（claude_history d950557）と作業リストの更新（nx_electrode_tool efa43c0）をコミットした。毎時の自動更新で push されるのを待つ ／ https://claude.ai/code/session_01CYJnVtdVBJLvpoUqssoSvc
- [ ] EPXgen予備 ／ （アーカイブ済みの同名セッションを引き継いだ新しいセッション）以前は外部待ちに分類していた。まだ新しい報告はない。相手からの回答を待つ ／ https://claude.ai/code/session_01CYJnVtoPyzhGyXoPg1Ufst
- [ ] テストネット ／ 補充を受け取り、推論が1回成功した（残高4.2 FLOP）。次の自動実行は 12/4 15:11 に予約済み。その結果を待つ ／ https://claude.ai/code/session_01CYJnVqTjUQjL5MMntpcdRF

## ✅ 完了
- [x] リモートでCopilot操作 ／ （新しいセッション）Copilot の操作を終えてタブを閉じた。要対応なし ／ https://claude.ai/code/session_01CYJnVudUiGnto6nDc3dBFY
- [x] キグチの試験結果におけるCu-10Al降伏応力 ／ Cu-10Al の硬さは HV0.5 で A条件 177HV・C条件 173HV と回答済み（HRB は換算の参考値、比較には HV0.5 を使う）。要対応なし ／ https://claude.ai/code/session_01CYJnVu3nutyZjEwgjtWqMW
