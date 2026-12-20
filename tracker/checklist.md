# Claude セッション進捗チェックリスト

最終確認: 2026-12-20 06:00 UTC
区分はセッション名の頭の絵文字で表示（🟥 / 🟧 / 🟦 / ✅）。✅ は仕事全体が終わったものだけ

## ⏰ 期限が近いもの
- [ ] 11/25 EDU00001 の修了予定 ／ 18本中11本が修了。残り6本は間に合わない見込み（M08 の S2 は期限切れ）。修了予定を延ばすか残りの進め方を決める（受講状況セッションは11/8にアーカイブ済み） ／ https://claude.ai/code/session_01CYJnVurKNhrYNxhR4zx29W
- [ ] 11/9 EDU00001 の M09 実践（PT など）／ 割り付け案はチェックリストに反映済み。当日実施し、終わったら結果を「M09実践形式まとめ」に伝える ／ https://claude.ai/code/session_01CYJnVugiBUHase4M39htmJ

## 🟥 判断待ち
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
- [ ] Claude使用量節約のセッション編成 ／ 許可の確認が出ているので開いて答える ／ https://claude.ai/code/session_01CYJnVucyCt3vy74Rpqnh3E
- [ ] SDF-CAM 相談役 ／ 許可の確認が出ているので開いて答える ／ https://claude.ai/code/session_01CYJnVrhTW4ALmZm1ccocFj

## 🟧 手作業
- [ ] リモートでCopilot操作 ／ チャットの読み取りと要約は完了。aaaa.vbとbbbb.vbはMicrosoftのサインインで止まったので、Copilotの画面から自分でダウンロードする ／ https://claude.ai/code/session_01CYJnVudUiGnto6nDc3dBFY
- [ ] バイメタル造形CAM自動化 ／ NX実機で dry_run のまま1回実行し、LAY03〜LAY16 と Cu 14個になるか確かめる。合っていれば dry_run を false にして本実行 ／ https://claude.ai/code/session_012fSWKeX93eEYPqMjqC6evx
- [ ] DRM付きPDF翻訳方法 ／ 推奨のA案（ページ画像を直接読む）を試すため、PDFの5〜10ページ分のスクリーンショットを用意して渡す ／ https://claude.ai/code/session_01CYJnVtcZ88E9UCnPYEQZGj
- [ ] エージェント構築 ／ 4枚の画像のコーナ部摩耗幅を顕微鏡で測って送る（Copilotでのラジアス構図測定は確認済み） ／ https://claude.ai/code/session_01CYJnVs7GTusDmomLm1YC2v
- [ ] Winroof形状特徴から欠陥分類エージェント構築 ／ 残りの試験1・2・4を実施して結果を貼る。feedback-logger.zipはDrive版を使う ／ https://claude.ai/code/session_01CYJnVq8cHEaQ3Q4DsR56gU
- [ ] EDU00001実施記録 ／ 点数を M14 90点・M15 100点に直し、進捗ファイル3か所を修正中。修正が終わったら内容を確認し、11/27 追記分の SharePoint デプロイも行う ／ https://claude.ai/code/session_01CYJnVrwwPTJTbFP6i3jHZu
- [ ] EPX_generator開発 ／ 配布に必要なのは epx_generator.py と epx_config.json（epx_attribute_names.json は属性名を変えた時だけ、formulas.json は不要）。差し替えて、牧野の実機で M-10 を確かめる ／ https://claude.ai/code/session_01CYJnVsKvTzDs3p8Uw2odVA
- [ ] 開発ツール作成 ／ （新しいセッションに引き継ぎ済み。指示待ち）前回の残り：USB を挿して反映し、NX 実機で確認する。終わったら次の指示を出す ／ https://claude.ai/code/session_01CYJnVrqMFWNzRXXdZXyYMz
- [ ] 入力UIツール作成 ／ （新しいセッションに引き継ぎ済み）Point エラーは NX で解決済みと記録。確認シート1〜10を実施して結果を報告する（気になる点は画面を送る） ／ https://claude.ai/code/session_01CYJnVs6ZoCMEziyjKo7JPJ
- [ ] EPXeditor開発 ／ 追加工は EDNC17 で入力し、最終調整値を EPX に書き戻して履歴を残す運用を推奨。EPX 再読込の挙動を牧野さんに確認する。最新は v3.8。社内 PC の Chrome での保存と、Hyper i 実機（HOLE03）も確かめる ／ https://claude.ai/code/session_01CYJnVssG8cFhWwBawCj2TH
- [ ] CAMエージェント構築 ／ Drive に保存された比較図4枚（COMP・AREA・ED_END・ED_START）を確認する。STL単体では ED_END の隅Rを3.3と過小評価（設計値6.5）、STEP併用なら一致 ／ https://claude.ai/code/session_01CYJnVsMhssa41wkKXGWYMN
- [ ] Copilot環境改善 ／ doc-review-kit.zip を作り直した（用語の指摘は Linter の結果だけ、MUST が0件なら「配布可（WANT n件）」と判定）。Copilot で改善ログを登録し、ZIP を差し替えて、もう一度レビューして確かめる ／ https://claude.ai/code/session_01CYJnVt5xMzd8pvaqQEtia4
- [ ] FLOP20260930 ／ セッションが以前のメッセージで示したコマンドを実行する ／ https://claude.ai/code/session_01CYJnVsHcZh7y7pvtFkyFbJ
- [ ] モアレ3D形状測定による欠陥観察 ／ 次の3つを行う：①依頼書の空欄（両品の材料・造形条件・切削取り代、モアレ装置名）を埋める ②材技に3点（装置の原理と分解能、凹みのしきい値、10〜20µm の割れの見え方）を確認する ③WinROOF 担当に、040235 と同じしきい値で8枚を処理できるか問い合わせる ／ https://claude.ai/code/session_01CYJnVtWfewxTeYgV1FFRdR
- [ ] M09実践形式まとめ ／ 11/9 の割り付け案と再造形での補完計画をチェックリスト §6 に追加し、progress §7 に順序変更を記録済み。11/9 に PT などを実施し、終わったら結果をセッションに伝える ／ https://claude.ai/code/session_01CYJnVugiBUHase4M39htmJ
- [ ] M14 学習目標と確認テスト ／ 1時間版の講義台本が届いた（確認テストとの整合とtodo更新はセッション側で作業中）。台本を確認し、GL提出文の【】を埋めて送る ／ https://claude.ai/code/session_01CYJnVurHQANEfMxrWC9AZ5
- [ ] M15教材作成 ／ 教材 PDF（v1.0.0）・講義台本・GL 提出文の下書きが届いた。提出文の宛名・署名・SharePoint リンク・期限を埋めて GL に送る ／ https://claude.ai/code/session_01CYJnVt7JjKeDRY242ZM8Q7
- [ ] Lasertec65 資料の自動参照 ／ 資料を _inbox/ に入れて「取り込んで」と頼めば、仕分け・重複除去・目次追記まで Claude が行う。資料を _inbox/ に入れて依頼する（削除は手動） ／ https://claude.ai/code/session_01CYJnVsKKzkipJPLEnaJQBT

## 🟦 外部待ち
- [ ] EPXgen予備 ／ （アーカイブ済みの同名セッションを引き継いだ新しいセッション）以前は外部待ちに分類していた。まだ新しい報告はない。相手からの回答を待つ ／ https://claude.ai/code/session_01CYJnVtoPyzhGyXoPg1Ufst
- [ ] EPXeditor予備 ／ 新しい予備セッション。作業は未着手。使うときに役割（Opus は設計・レビュー、Sonnet は実装・調査）を伝えて指示を出す ／ https://claude.ai/code/session_01CYJnVsKhpb4yJMhSJB6Les
- [ ] SDF-CAM 完了報告 ／ v0.1.1 の説明を決定版に更新済み、「見込みが大きすぎる」は v0.2.0 で修正 ／ https://claude.ai/code/session_01CYJnVt8C3p8GL5Sxjppeuu
- [ ] SDF-CAM 工具データ作成 ／ 工具条件の材質・用途別の拡張を採用。相談役の開始連絡まで XML とスクリプトは変更しない ／ https://claude.ai/code/session_01CYJnVtsptPN7iqrBhttunf
- [ ] SDF-CAM 御用聞き ／ install-check の仕様を整理済み、許容差は Windows の結果を見て決め直す ／ https://claude.ai/code/session_01CYJnVq7LNs7Eo7kZefpexh
- [ ] SDF-CAM 企画 ／ v0.1.2 のコミットは 16:15 ごろ（時間帯不明）、E007 と head4 の実行待ち ／ https://claude.ai/code/session_01CYJnVujrwXd85uNeyB8nmy
- [ ] SDF-CAM 検証 ／ 開発の v0.1.2 コミット（16:15 ごろ、時間帯不明）を待って確認を始める ／ https://claude.ai/code/session_01CYJnVrWzhrNUtiFD59gx5v
- [ ] SDF-CAM Utility ／ Windows 版 wheel 23点を取得し御用聞きへ送付済み、抜けと版違い3点は御用聞きが判断 ／ https://claude.ai/code/session_01CYJnVs7pDAMGWwMgpWAFFM
- [ ] FLOPテストネット ／ 補充待ち、faucet が混雑を返すので90秒おきに再試行中 ／ https://claude.ai/code/session_01CYJnVt1RWxcQMFz8h3nQjd
- [ ] SDF-CAM 開発 ／ 全テストと E007 確認の完了待ち、16時15分ごろ（時間帯不明）コミット予定 ／ https://claude.ai/code/session_01CYJnVtzg9QUgJD5jaA3rck
- [ ] SDF-CAM ダッシュボード ／ ページ版を停止し、表示の修正をコミット 07af252 に入れた。相談役経由の次の依頼待ち ／ https://claude.ai/code/session_01CYJnVunyiRU3KwHC2kdhua
- [ ] SDF-CAM 調査 ／ 衝突判定の先行文献調査を終え、相談役と企画に共有済み ／ https://claude.ai/code/session_01CYJnVumHX85wX1B9uRpjBY
- [ ] FLOP進捗ダッシュボード ／ ダッシュボードは自動で稼働中、Sonnet で継続対応 ／ https://claude.ai/code/session_01CYJnVuLhR1YNWHvGzuZAWB

## ✅ 完了
- [x] M05めも ／ A-003はコミット127dd60に含まれ済みで、残りの作業なし ／ https://claude.ai/code/session_01CYJnVtviGdF5vdGCZLEoJF
- [x] キグチの試験結果におけるCu-10Al降伏応力 ／ Cu-10Al の硬さは HV0.5 で A条件 177HV・C条件 173HV と回答済み（HRB は換算の参考値、比較には HV0.5 を使う）。要対応なし ／ https://claude.ai/code/session_01CYJnVu3nutyZjEwgjtWqMW
- [x] FLOP勉強 ／ FLOPの概要説明が完了（本番は2027年1〜3月予定、報酬・stakeの詳細は仕様未確定）。続きを聞くなら新たに質問 ／ https://claude.ai/code/session_01CYJnVsaGBkn7M4rkeW46f8
- [x] Perpdex残高付きウォレットポートフォリオ ／ 完了（ユーザー判断。変更はコミット済み・未プッシュ、見送り項目は見送りのまま） ／ https://claude.ai/code/session_01CYJnVq98XHR73EeyT6aS2h
