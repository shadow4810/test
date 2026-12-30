# Claude セッション進捗チェックリスト

最終確認: 2026-12-30 01:00 UTC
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

## 🟧 手作業
- [ ] SDF-CAM 窓口 ／ hyperMILLで粗加工するときのヘリカルの径と角度、傾斜の角度を確認して返信する（V56i、φ20ボール。記入用の質問票は SampleSTL/_raw/check/center_cut_question.pdf）。削り残り部加工のNC、工具の径とR、設定画面のスクショを SampleSTL/_raw/in/hypermill_corner_nc/ に入れ、TEST04B の確認結果とあわせて伝える（実施済みか未確認）。12/27 05:00 UTCの質問は記録から消えて作業が進んでいる（答えたかは未確認）。v0.2.1は条件付き合格（「検証」の報告、条件5件）。153ファイル（6.3GB）を削除し空き17GBと報告（先の削除候補35件・約17GBが含まれるかは未確認）。v0.2.2は既知の不具合付きで「検証」へ回す方針。進入順は外→ヘリカル→傾斜でv1.1.0に確定。細溝は傾斜で下り、最下段のみ段ごとに工具を上げる（試作結果は1/8夜の予定、時間帯不明）。隅取り線のカクつき修正をv1.2.0の完了条件に追加。TEST06をお試し画面 http://127.0.0.1:8090/home で確認する（部品は直前のv0.2.2。NCは実機に掛けない）。v0.2.2は検証中、v0.2.3は計算中と報告。リブ電極は厚さ5mm以下かつ高さが厚さの8倍以上で対象外と表示。v0.2.3は1/16より遅れる見込みで、合格線の細部と新しい日は1/1までに決まる。12/29朝に三叉路の絵が届く予定。狭いポケットの自動省略はv1.1.0に決定、細かい決まり2件は1/1までに絵と選択肢付きで確認が来る予定。隅取りの重ね試作は12/30朝に確認予定。治具の渡し方の注意を1/5週の手順書下書きとv0.2.1・v0.2.2の説明に追記済み（Drive claudecode/out_sdf_cam/02_説明/）。VERICUT試し（NC6本・工具3種類）は1/9頃に一式がそろい、1月末までの都合のよい日に実施する。v0.2.2の合格見込みは1/7。v0.2.2の説明と会社向け警告を修正し、Driveの02_説明に置き直し済み。12/29 23:36 UTCの対応待ちは解消（何に答えたかは未確認）。首の当たりは残り2か所でv0.2.3で修正、突き加工14件も調査中と報告 ／ https://claude.ai/code/session_01CYJnVtwPhU118zZsjAZthf
- [ ] SDF-CAM 相談役 ／ 1/5以降、VERICUT設定とV56iパラメータを確認する。使用量のリセット（月曜）の後に、再集計を見て、相談役のモデルを Fable に戻すか Opus のままにするか決める（v1.1.0はリブ電極を対象外と明記して配布、v1.2.0は隅取り優先の方針を窓口へ伝達済み。モデルは縮めず、元のモデルで負の削り代を使って計算する方針。次の区切りは12/29昼と12/31〜1/1。小さい工具の扱いの相談は済んだか未確認）。首とフラット削り代は窓口へ渡し、TEST02を流し直し中と報告。12/29の対応待ちは解消（答えの内容は未確認）。狭いポケットの除去をv1.1.0の案に入れて窓口へ渡し、残作業を確認中 ／ https://claude.ai/code/session_01CYJnVrhTW4ALmZm1ccocFj
- [ ] FLOP 相談役 ／ 端末停止の通知をGoogleで設定し、メールが届いたら知らせる（済んだか未確認）。3paleの1本目は失敗（残高-2.24）、7silverの1本は期限切れと報告。「3paleで最低額を1本撃ってよいか」の質問は消えた（回答したかは未確認）。boarders台の決済停止で撃ち待ち、戻れば自動再開。番号を替えて申請し直す質問は記録から消えた（回答済みかは未確認）。3silverは決済完了。20分ごとに入金と運営の返信を自動で確認中。6paleは28ターンで決済済み。leccaは50ターンで待機中、20分決済は7本で条件の8本まであと1本と報告。faucet申請の結果待ちで、返事が来れば自動で再申請に進むと報告 ／ https://claude.ai/code/session_01CYJnVqQuojcRw5VYqMyZGz
- [ ] SDF-CAM 判断 ／ 1/5に会社でhyperMILLの傾斜角、ヘリカルの径と角度、φ20 Walter工具の底の中心に刃があるかを確認して伝える（それまで傾斜角は暫定3度。「窓口」の依頼と同じ確認）。等高線の4か所の質問は要約から消えた（回答済みかは未確認）。TEST03の比較は残面29→7で厚み増なし、溝底の試作へ進むと報告。V字谷を溝と間違える件は試作で解消し、v1.2.0の隅取り候補に採用（切削シミュレーションでの検証は未了）。TEST06の真下進入を細かい線で数え直し中（12/30夜に結果、時間帯不明）。通常の粗加工はv1.1.0に入れ、細溝の試作は1/8夜に結果見込み。v0.2.2はTEST03の2面を既知の不具合として記載。隅取り線の角のカクつきをv1.2.0で直す予定で、前後の絵を提示する予定。実機で使う前は注意（φ2の工具で約2mmを一度に削る行がv0.2.0からあるとの報告あり）。治具計算の安全に関わる不具合と、自動計画でもホルダが部品に当たる不具合をv0.2.2で修正中、12/30に再提出予定。隅取りの重ね試作はv1.2.0に採用、12/30に比較図を提示予定。外壁の縁の削り残し2件は1/5夜に報告予定。リブ段抜けの直しは本体に入れず見送り。v0.2.3は1/30より遅れ、1/5に日付を出し直す予定。v0.2.3の直しの結果は1/3夜の見込み。v0.2.1の試用一式は1/4に渡す予定（Windowsでの確認は未実施）。試作2件を採用と報告。TEST04BのVERICUT試験の内容が確定し、日程は1/5に再提示予定。壁に触れて下りる4か所の直しを試験形9つで確認中と報告。v0.2.2は本体に入ったと報告。shape_wallsの真下進入は残り22か所で、細かい素材表での再計測は1/3夜の予定。shape_holesの深穴の削り残しを修正中。v0.2.3の合格線を提示し、判断は1/1までと報告 ／ https://claude.ai/code/session_01CYJnVu7wT8XBki8nH4mvD9
- [ ] SDF-CAM 完了報告 ／ v0.2.1の粗加工NCは実機で使わない（使用禁止の見出しを説明に追加済み）。ほかのNCも実機で使う前に、v0.2.1の説明（02_説明）を見てNCの始まりの行を確認し、治具との当たりは別の方法でも確かめる（治具の当たりの見落としはv0.2.3で修正予定）。試用の結果があれば伝える。狭い深い溝の直しをv0.2.2に入れるかの質問は要約から消えた（回答済みかは未確認）。試作CR2-x・C1-n・AF1・VF1-s・NR1-b・AF1-b・CR2-y・CR2-sl・CR2-zを「開発の記録_YWT」に追記済み（いずれも製品未反映）。削り残し粗加工の進入順を「外から→ヘリカル→傾斜」に直した資料（md・PDF）をDriveに配置済み。v1.1.0のリリースノートと手引きに「リブ電極は対象外」を追記しDriveに置き直し済み。試作RE1・SP1-s・PO2・CR2-ov・EG1-aも開発の記録に追加済み（製品未反映）。治具の渡し方の注意を3文書に追記しDriveに配置済み。12/29に試作2件を開発の記録へ追加しDriveに配置。続けて比較表ツールVG1も追加（103ページ、製品の不具合3件を補足に記載、検証と実機確認は未実施）。v0.2.2の説明に、全工程の真下進入（仕上げ・隅取り含む約130か所、最大16.5mm）の警告を追記しDriveに置き直し済み。リブ仕上げの取り代の直し方を検討中。自作STEPは64件中63件が読めた。最大のbumper_cavityは12GBの上限でも読めず、記録をDriveに配置（開発への返信は未送信） ／ https://claude.ai/code/session_01CYJnVqonxXmYUoDvZEDn9m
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
- [ ] SDF-CAM データ整備 ／ 削除の質問（不要ファイル35件・約17GB）は要約から消えた（回答済みか、削除したかは未確認。「窓口」にも同じ件あり）。hyperMILLの確認値を書き込む質問票を作成済み（SampleSTL/_raw/check/center_cut_question.pdf、A4 1枚）。工程別の軌跡の絵6枚は pics_0105/ に作成済み。治具4種の寸法一覧を作成済み（丸座は不明。SampleSTL/_raw/check/fixture_dims.md）。TEST06の溝底に届くボール工具99本の一覧を作成済み（φ3で届く物はなし。SampleSTL/_raw/check/long_neck_ball_test06.md）。質問票からWalter F2239（φ20）を外し、11シリーズに修正済み。v0.2.2の導入手順書を突き合わせ、「中仕上げ」の抜けを「開発」へ差し戻して修正待ち ／ https://claude.ai/code/session_01CYJnVqLRvK78oHoWG35RGt
- [ ] SDF-CAM 開発 ／ 12/30 00:58 UTCに更新あり、実行中。報告の要約がなく、内容は未確認。あなたの作業は確認できていない ／ https://claude.ai/code/session_01CYJnVt3SZWP8K6VmwWecwF
- [ ] SDF-CAM 検証 ／ v0.2.1は条件付き合格（条件5件、中身は要約にない）。v0.2.1の粗い格子での測定は完了し、TEST02・部品Dを0.1mmで再測定中。TEST03のNC差の原因は特定済み（中身は要約にない）。v0.2.2の検証はTEST04A/Bが異常なし、部品Cが問題なし。TEST06は完了（溝1に約15mmの残りを記録）。部品Aは首の重なり解消。部品Bは干渉0。v0.2.2の全テストで1件不合格、競合が原因との見立てで、計算後に20回再実行する予定。TEST02を切削シミュレーション中で、合否はこのあと。v0.2.0は治具8組で治具への当たりを検出できず、v0.2.3で修正予定。実機での再起動確認は未実施。あなたの作業なし。v0.2.2は条件付き合格と報告（条件の中身は要約にない）。TEST04Bを計算中。TEST06のリブ溝で線超え886か所と報告、残りの切削計算を待機中 ／ https://claude.ai/code/session_01CYJnVuWdxapvEGny3EuhhJ
- [ ] SDF-CAM 調査 ／ 削り残し粗加工のらせん進入を採用し、v1.2.0に入れる（数えの結果は「開発」が12/30夜までに出す、時間帯不明）。特表2022-522901の登録後請求項は配布前に読む。浅い段の水平削り案を採用し、試作を「開発」に依頼済み（12/31夜の見込み、時間帯不明）。J-PlatPatでの権利確認は済んだか未確認。傾いた溝は一方向で削る方針に決定し、特許資料に2件追記済み。粗加工の戻りの早送り調査は報告済み（現場の送り値は未確認）。隅取りCR2-ov案は守る作り7つに限って進めると記録。特許2024-073927はv1.1.0前に確認予定。特許6691851との比較と決定を資料に追記しDriveを更新済みで、「判断」からの連絡待ち。次のv1.1.0配布前の特許比較の時期は「判断」が知らせる。つながったポケット判定はv1.1.0に決定、特許比較は9件に訂正。閉じた輪と水平戻りの両進入形に守る作り5つを採用。窓口の連絡待ち。仕上げ工程の特許確認を終え、Drive保存と「判断」への返信へ進むと報告。工具回数の机上計算は1/3夜まで（時間帯不明）。あなたの作業なし。権利の確認は完了し、進行中の作業はないと報告 ／ https://claude.ai/code/session_01CYJnVsZfxmoZyHPV49YADs
- [ ] EPXgen予備 ／ （アーカイブ済みの同名セッションを引き継いだ新しいセッション）以前は外部待ちに分類していた。まだ新しい報告はない。相手からの回答を待つ ／ https://claude.ai/code/session_01CYJnVtoPyzhGyXoPg1Ufst

## ✅ 完了
- [x] M05めも ／ A-003はコミット127dd60に含まれ済みで、残りの作業なし ／ https://claude.ai/code/session_01CYJnVtviGdF5vdGCZLEoJF
- [x] キグチの試験結果におけるCu-10Al降伏応力 ／ Cu-10Al の硬さは HV0.5 で A条件 177HV・C条件 173HV と回答済み（HRB は換算の参考値、比較には HV0.5 を使う）。要対応なし ／ https://claude.ai/code/session_01CYJnVu3nutyZjEwgjtWqMW
- [x] SDF-CAM 御用聞き（終了） ／ 9件を判断へ引き継ぎ済み、自身の仕事は完了 ／ https://claude.ai/code/session_01CYJnVq7LNs7Eo7kZefpexh
