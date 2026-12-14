# MUSEUM × VILLA SORA VISUAL UPGRADE — 候補報告（2026-12-14）
- プレビュー: https://396in369.github.io/museum-villa-sora-preview/ （別URL、公開版ミュージアム未変更、HTTP 200・配信index md5一致実測）
- 制作: AGY（agy CLI、Google AI Pro契約枠、追加課金なし）。Codexは契約上限到達のため不使用。AGY工程約13分（初回はheadless権限自動拒否で無効、2回目で完成）。全体約29分。
- 消費実測: AGYトークン数はCLI出力に表示なし（欠測）。金額換算なし。
- 改善: 材質（プロシージャル漆喰/チーク/ヘアライン金属、建築37・植物12マテリアルへAO/コースティクス/フレネル/風揺れ注入）、光（静的焼き込み影PCFSoft、PMREM 1024×512、GLSL大気スカイ、水面反射+コースティクス）、配置（外周庭園ループ、ランタン/ベンチ、各室ベンチ・ルーバー・パーゴラ、West Waterfall Belvedere 6段階段をgetGroundHeightで上下通行可）、性能（BENCHMARK001 B Optimized: 静的1251メッシュ→101バッチ、draw call約1150削減、ライト13→6プール、距離カリング）。
- 保持: 7エリア・11展示・音楽/ポップアップ・HUD・4カメラ・PC/スマホ入力・衝突/落下防止・manifest（AGY報告＋実描画で入口確認）。
- サイズ: index 359,751B（gzip 90,427B、改善前302,233B/gzip74,289B）、資産総量約8.4MB（200MB上限内）、loadBytes実測5,283,820B。
- 検証: ヘッドレスChromium（SwiftShader、640×360）で実描画スクリーンショット取得（preview-entrance.jpg）、consoleエラー0、__WE/canvas確認。SwiftShader FPSは実機性能を示さないため不採用。実機（iPhone）FPS・発熱・タッチ操作は未測定、ウォルト実機評価待ち。
- commit: 0c2a2bc（396in369/museum-villa-sora-preview main）。公開版反映は別GO。
