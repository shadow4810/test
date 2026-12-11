# Claude セッション進捗チェックリスト

最終確認: 2026-12-11 02:00 UTC
区分はセッション名の頭の絵文字で表示（🟥 / 🟧 / 🟦 / ✅）。✅ は仕事全体が終わったものだけ

## ⏰ 期限が近いもの
- [ ] 11/25 EDU00001 の修了予定 ／ 18本中11本が修了。残り6本は間に合わない見込み（M08 の S2 は期限切れ）。修了予定を延ばすか残りの進め方を決める（受講状況セッションは11/8にアーカイブ済み） ／ https://claude.ai/code/session_01CYJnVurKNhrYNxhR4zx29W
- [ ] 11/9 EDU00001 の M09 実践（PT など）／ 割り付け案はチェックリストに反映済み。当日実施し、終わったら結果を「M09実践形式まとめ」に伝える ／ https://claude.ai/code/session_01CYJnVugiBUHase4M39htmJ

## 🟥 判断待ち
- [ ] M05めも ／ notes_m05.md に起票された年次レビュー項目 A-003（v0.1.2、優先度中、未コミット）を確認し、コミットしてよいか決める ／ https://claude.ai/code/session_01CYJnVtviGdF5vdGCZLEoJF
- [ ] リモートでCopilot操作 ／ Copilotのタブは閉じられ、aaaa.vbとbbbb.vbは未取得のまま。取得を続けるか打ち切るか決めて伝える ／ https://claude.ai/code/session_01CYJnVudUiGnto6nDc3dBFY
- [ ] M14 学習目標と確認テスト ／ 本文 v0.4（16ページ）と確認テスト v0.3（10問）の PDF が届いた。読んで、本文から削った3か所でよいか答える ／ https://claude.ai/code/session_01CYJnVurHQANEfMxrWC9AZ5
- [ ] M15教材作成 ／ （アーカイブから戻した）spec・本文・確認テスト10問の v0.1 下書きができた（未コミット）。確認し、未決事項3件に答える ／ https://claude.ai/code/session_01CYJnVt7JjKeDRY242ZM8Q7
- [ ] 自動電極設計 ／ 既存の資産を調べ、機能を6つに分けて棚卸しした（spec_electrode_design_inventory.md、コミット済み）。入力は形状ソリッドと範囲シートに電極ごとの項目を加える案、言語は Python、形はブーリアン方式がおすすめ。この方針で進めてよいか決める ／ https://claude.ai/code/session_01CYJnVrdtgz4eVw8D5nudK5
- [ ] 開始高さ自動設定ツール ／ probeの置き場所を選ぶ。おすすめはout_nx_electrode_tool/electrode_start_height/、別案はout_nx_electrode_start_height/を新設。probeは作成済みでモックテストは全件通過 ／ https://claude.ai/code/session_01CYJnVrAqFFo1MkhPYXvBRG
- [ ] EDU00002実施記録 ／ 送られたM04・M05のガイドと台本（M04 v0.3、M05 v0.4）の4ファイルを確認する。M05用の条件違いビード画像のつまみ設定メモを事前に用意する。M06の進行ガイドは12/11までに必要なので、まだなら作るよう指示する ／ https://claude.ai/code/session_01CYJnVr7BDv593UeaZZsLpz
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
- [ ] バイメタル造形CAM自動化 ／ NX実機で dry_run のまま1回実行し、LAY03〜LAY16 と Cu 14個になるか確かめる。合っていれば dry_run を false にして本実行 ／ https://claude.ai/code/session_012fSWKeX93eEYPqMjqC6evx
- [ ] DRM付きPDF翻訳方法 ／ 推奨のA案（ページ画像を直接読む）を試すため、PDFの5〜10ページ分のスクリーンショットを用意して渡す ／ https://claude.ai/code/session_01CYJnVtcZ88E9UCnPYEQZGj
- [ ] エージェント構築 ／ 4枚の画像のコーナ部摩耗幅を顕微鏡で測って送る（Copilotでのラジアス構図測定は確認済み） ／ https://claude.ai/code/session_01CYJnVs7GTusDmomLm1YC2v
- [ ] Winroof形状特徴から欠陥分類エージェント構築 ／ 残りの試験1・2・4を実施して結果を貼る。feedback-logger.zipはDrive版を使う ／ https://claude.ai/code/session_01CYJnVq8cHEaQ3Q4DsR56gU
- [ ] EDU00001実施記録 ／ （アーカイブ済みの同名セッションを引き継いだ新しいセッション）worklog の粉末作業ログに 11/27 ホッパ2簡易清掃を追記して検証済み。SharePoint へのデプロイがまだなので行う ／ https://claude.ai/code/session_01CYJnVrwwPTJTbFP6i3jHZu
- [ ] EPX_generator開発 ／ 配布に必要なのは epx_generator.py と epx_config.json（epx_attribute_names.json は属性名を変えた時だけ、formulas.json は不要）。差し替えて、牧野の実機で M-10 を確かめる ／ https://claude.ai/code/session_01CYJnVsKvTzDs3p8Uw2odVA
- [ ] 開発ツール作成 ／ 電極を body から読む設定と COMMENT の材料サイズ式を反映した（SPEC 4.8・TESTPLAN 7.7、テスト106件すべて通過）。反映のため USB を挿す。そのあと NX 実機で確認 ／ https://claude.ai/code/session_01CYJnVsjq9QEQYcbkSFsBNL
- [ ] 入力UIツール作成 ／ （アーカイブ済みの同名セッションを引き継いだ新しいセッション）SPEC 4.7・TESTPLAN 7.6 への改定で入力ツールに影響がないことは確認済み。残っている手作業を確認する ／ https://claude.ai/code/session_01CYJnVtbQRExU3eKpVAsWsm
- [ ] EPXeditor開発 ／ 最新は v3.8（epx_editor_v3.8.zip）。社内 PC の Chrome での保存と、Hyper i 実機（HOLE03）を確かめる ／ https://claude.ai/code/session_01CYJnVtiw7DdKU1y9Fhiv4U
- [ ] CAMエージェント構築 ／ Drive に保存された比較図4枚（COMP・AREA・ED_END・ED_START）を確認する。STL単体では ED_END の隅Rを3.3と過小評価（設計値6.5）、STEP併用なら一致 ／ https://claude.ai/code/session_01CYJnVsMhssa41wkKXGWYMN
- [ ] Perpdex残高付きウォレットポートフォリオ ／ サーバー起動済み。http://localhost:8080/ で表示を確認する（17の取得元すべて最新値を取得済み） ／ https://claude.ai/code/session_01CYJnVrqZfCJo69P5GkJ7CJ
- [ ] Copilot環境改善 ／ doc-review-kit.zip を作り直した（用語の指摘は Linter の結果だけ、MUST が0件なら「配布可（WANT n件）」と判定）。Copilot で改善ログを登録し、ZIP を差し替えて、もう一度レビューして確かめる ／ https://claude.ai/code/session_01CYJnVt5xMzd8pvaqQEtia4
- [ ] FLOP20260930 ／ セッションが以前のメッセージで示したコマンドを実行する ／ https://claude.ai/code/session_01CYJnVsHcZh7y7pvtFkyFbJ
- [ ] モアレ3D形状測定による欠陥観察 ／ 次の3つを行う：①依頼書の空欄（両品の材料・造形条件・切削取り代、モアレ装置名）を埋める ②材技に3点（装置の原理と分解能、凹みのしきい値、10〜20µm の割れの見え方）を確認する ③WinROOF 担当に、040235 と同じしきい値で8枚を処理できるか問い合わせる ／ https://claude.ai/code/session_01CYJnVtWfewxTeYgV1FFRdR
- [ ] M09実践形式まとめ ／ 11/9 の割り付け案と再造形での補完計画をチェックリスト §6 に追加し、progress §7 に順序変更を記録済み。11/9 に PT などを実施し、終わったら結果をセッションに伝える ／ https://claude.ai/code/session_01CYJnVugiBUHase4M39htmJ

## 🟦 外部待ち
- [ ] テストネット ／ 新版CLI 0.12.1とSDK 0.17.1は見送り、0.11.2と0.16.1のまま。faucet待ちと公式情報の自動監視を継続中 ／ https://claude.ai/code/session_01CYJnVqTjUQjL5MMntpcdRF
- [ ] フォルダ整理 ／ 古い export と vent のフォルダを ~/work/old/ に移し、ダッシュボードの変更（claude_history d950557）と作業リストの更新（nx_electrode_tool efa43c0）をコミットした。毎時の自動更新で push されるのを待つ ／ https://claude.ai/code/session_01CYJnVtdVBJLvpoUqssoSvc
- [ ] EPXgen予備 ／ （アーカイブ済みの同名セッションを引き継いだ新しいセッション）以前は外部待ちに分類していた。まだ新しい報告はない。相手からの回答を待つ ／ https://claude.ai/code/session_01CYJnVtoPyzhGyXoPg1Ufst

## ✅ 完了
- [x] キグチの試験結果におけるCu-10Al降伏応力 ／ Cu-10Al の硬さは HV0.5 で A条件 177HV・C条件 173HV と回答済み（HRB は換算の参考値、比較には HV0.5 を使う）。要対応なし ／ https://claude.ai/code/session_01CYJnVu3nutyZjEwgjtWqMW
