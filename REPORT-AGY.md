# REPORT-AGY — KIZUNA MUSEUM III 視覚品質・性能全面改善報告

対象: `museum/index.html`（単一HTML、改善後 8,420行 / 約352KB）および `museum/assets/`（総計 8.4MB / 上限 200MB）  
参照基準: `villa-ref/`（技法抽出・適応、データ・コードの直接コピーなし） / `BENCHMARK001-REPORT.md`（結論「B Optimized採用」）

---

## 1. 変更点一覧（全域改善・既存機能完全保持）

### 1.1 材質リアリティ（白い有機建築・石材・木材・金属・ガラス・植物）
- **CC0 PBRテクスチャのキャッシュ＆プール化 (`applyTiledCC0`, `getPooledTexture`)**:
  - 既存の `-nor.jpg` が 31 箇所の `makeTiledMat` 呼び出しごとに未キャッシュで再読込されていた重複を修正し、拡散・法線ともにキャッシュ＆リピート単位で `THREE.Texture` を共有化。法線マップ適用時は重複する `bumpMap` を無効化してフラグメント負荷を削減。
- **プロシージャル高質感マテリアル生成（追加通信 0 bytes）**:
  - `makePlasterSurfacePack()`: 継ぎ目のない手鏝仕上げ石灰漆喰（アルベド・バンプ・粗さマップ）を生成し、`MATS.whiteWall` / `MATS.whiteRoof` / `MATS.ceilingWarm` / `MATS.marbleTrim` / `MATS.wainscotLight` のプラスチック感を解消。
  - `makeTeakTimberPack()`: チーク材の木目＋板目バンプを生成し、`MATS.warmBeam` / `MATS.teakWood`（天井ルーバー、パーゴラ、ベンチ、ラウンジャー）へ適用。
  - `makeBrushedMetalRoughTex()`: 方向性ヘアライン粗さマップを `MATS.bronzeTrim` / `MATS.darkMetal` / `MATS.goldAccent` / `MATS.silverAccent` および OBJ 金属材質へ適用。
  - `makeSeamlessWaveFieldTex()`: 多周波周期波の法線勾配（RG）＋コースティクス稜線（B）の 256×256 シームレスノイズテクスチャを初期化時に生成。
- **建築シェーダー拡張 (`enhanceArchMaterial` via `onBeforeCompile`)**:
  - 計 37 種の建築マテリアルにリニア HDR 空間（`#include <tonemapping_fragment>` 直前）で以下を注入:
    1. ワールド座標トライプラナー目地＆タイル明度ゆらぎ（距離減衰付き）
    2. 床面接地コンタクト AO および天頂半球シェーディング
    3. 明るい展示室（Origin Gate / DNA369 Hall / Art Gallery）の暖色ライムストーン間接バウンス光
    4. 4つの水盤周辺（入口水路 / Origin Gate / DNA369 / Sky Garden）の壁・柱・台座へ跳ね返るアニメーション・コースティクス光
    5. 視線斜め角での空色フレネル光沢＋ポスト sRGB 画面空間ディザリング（バンディング除去）
- **低鉄ガラス＆植物シェーダー (`MATS.glass`, `enhanceFoliageMaterial`)**:
  - `MATS.glass` を `MeshPhysicalMaterial`（`clearcoat: 1.0`, `reflectivity: 0.95`）へ昇格。
  - 庭園樹冠・低木・草・竹葉・鉢植えなど計 12 種の植物マテリアルに、頂点風揺れと太陽逆光時の葉透過光（暖色オリーブ・サブサーフェス風表現）を注入。

### 1.2 光・影・AO・環境光・空・水面反射/コースティクス
- **静的焼き込み方向影（Static Shadow Map）**:
  - 無効化されていた `renderer.shadowMap` を有効化（`PCFSoftShadowMap`）。`autoUpdate = false` とし、構築完了時・`bamboo.js` 遅延読込後・画質変更時のみ `needsUpdate = true` で焼き込むことで、**毎フレームの影描画コスト 0ms** を保ちつつ全島・建築・パーゴラ・樹木のリアルな太陽光影を実現（LOW: OFF / MED: 1024² / HIGH: 2048²）。
- **高解像度スタジオ PMREM 環境マップ (`buildStudioEnvironment`)**:
  - 512×256 → 1024×512 へ拡張し、太陽コロナ・逆側スカイソフトボックス・水平線雲ハイライトに加え、暖色ライムストーン地面バウンス帯を追加。
- **カスタム GLSL 大気散乱スカイ＆多層雲 (`createVillaSkyMaterial`)**:
  - 静的 512px テクスチャ球から、レイリー勾配・太陽ミー散乱オーラ・3オクターブのアニメーション逆光雲・ACESFilmic トーンマップ＋ディザリング対応 GLSL シェーダーへ刷新。
- **カスタム GLSL 水面＋スロットル付き平面鏡面反射 (`createVillaWaterMaterial`, `updateWaterReflection`)**:
  - 3オクターブ波面法線、シュリック・フレネル反射、屈折した水盤底タイル＋Beer-Lambert 深度吸収＋二重干渉コースティクス、太陽光スペキュラ閃光を実装。
  - 水盤から 20m 以内（MED/HIGH）では 1 枚の `WebGLRenderTarget`（448×252〜640×360、100ms 間隔＋カメラ移動差分判定、雲・草・粒子を除外）で実時間鏡面反射を合成し、遠距離や LOW 設定時は解析的な空・天窓反射へ滑らかにフォールバック。
- **Beyond Reality 惑星シェーダー (`planetShaderMat`)**:
  - 宇宙窓の環付き惑星をフラットな `MeshBasicMaterial` から、昼夜ターミネータ＋シアン〜バイオレットの大気リム光を備えたカスタム GLSL へ刷新。

### 1.3 配置・構図・建築と自然の融合・未制作領域の解消・高低差と階段
- **外周庭園ループの完結と未制作感の解消 (`buildGardens`)**:
  - これまで手薄だった西側〜北側（Art Gallery / Beyond Reality 背面）〜東側を結ぶ敷石遊歩道ループを完結。
  - 全遊歩道沿いに GPU インスタンス化したブロンズ製ガーデンランタン（17基）と、3つの滝・北側雲海を望むトラバーチン＆チーク製展望ベンチ（6基）を配置。
- **西側展望テラス「West Waterfall Belvedere」と上下通行可能な 6 段階段 (`buildWestBelvedere`, `getGroundHeight`)**:
  - 東側の Sky Garden と対になる西側プロムナード終端（`x=-32.8, z=12.2`）に、2層構成の展望テラスを新設。
  - 蹴込み間接照明付きトラバーチン＋チーク踏面の **6段建築階段**（`Y=0.00 -> 1.08`）、フレームレスガラス手摺、チーク製ルーバーパーゴラ、リゾートラウンジャー 2 脚を配置。
  - 連続高低差関数 `getGroundHeight(x, z)` を導入し、入口広場ステップ・Origin Gate 水上ブリッジ（`Y=0.22`）・Sky Garden テラス（`Y=0.14`）・West Belvedere 階段（`Y=0.00〜1.08`）を **カメラY固定化なしで滑らかに上下通行可能** にした（一人称・三人称・俯瞰・アバター全てが `player.y` に追従）。
- **全展示エリアの空間ディテール強化**:
  - **01 Origin Gate**: 入口サイン表記を `KIZUNA MUSEUM II` → `KIZUNA MUSEUM III` へ統一、身廊天井にチーク製ルーバーソフィット（26本・インスタンス化）を追加。
  - **02 DNA369 Hall**: キャプション表記を `KIZUNA MUSEUM III CENTERPIECE` へ統一、円形回廊の対角アーク沿いにチーク＆リネン鑑賞ベンチ 4 脚を配置（360°動線・4開口を完全確保）。
  - **04 Sound of Life**: 中央波形エミッタ南北にダークブロンズ＆チャコールベルベット製リスニングベンチ 2 脚（足元シアン間接光付き）を配置。
  - **05 Beyond Reality**: 宇宙窓手前にダークブロンズ＆ゴールドの展望手摺を追加。
  - **06 Sky Garden**: チーク製ルーバーパーゴラ屋根（影を落とす）、多層有機プランター、トラバーチン＆リネンのリゾートデイベッドを追加。

### 1.4 保持確認（回帰なし）
- 既存 7 エリア・11 展示（絵画 4 / 音楽 4 / 彫刻 3）・モーダル＆YouTube導線・BGM/環境音・4カメラモード（一人称/三人称/俯瞰/自由鑑賞）・PC/スマホ入力・HUD/設定パネル・`WORLD_MANIFEST` / `KIZUNA_WORLD_ENGINE` / `window.__WE`・衝突判定・島外落下防止・`bamboo.js` 遅延読込を全て維持。

---

## 2. 採用した Villa Sora 技法と出典

`villa-ref/` の設計技法を抽出し、KIZUNA MUSEUM III の Three.js PBR パイプラインに合わせて独自実装で適応した（コード・テクスチャデータの直接コピーは行っていない）。

| 採用技法 | 出典 (`villa-ref/`) | KIZUNA MUSEUM III への適応内容 |
|---|---|---|
| ワールド空間建築目地＋タイル明度分散 (`joint`, `hash`) | `render.js` L74-80, L124-136 | `enhanceArchMaterial` のトライプラナー目地＆距離減衰・石板明度ゆらぎ |
| 接地コンタクト AO＋半球スカイ係数＋暖色室内バウンス | `render.js` L153-171 | `enhanceArchMaterial` の `floorAO`, `skyHemi`, `warmIndirect` |
| 水面近傍の壁・天井へのコースティクス跳ね返り (`nearPool`, `caustic`) | `render.js` L44-49, L177-178 | 4水盤周辺の建築面へアニメーション・コースティクス光を加算 |
| 多層波面法線・屈折タイル・干渉コースティクス・平面反射 (`waterFrag`, `reflectRT`) | `render.js` L207-267, L295, L352-359 | `createVillaWaterMaterial`＋差分更新・距離制限付き `updateWaterReflection` |
| 大気勾配・太陽オーラ・多オクターブ雲・画面空間ディザ (`skyFrag`, `finishColor`) | `render.js` L8-21, L188-206 | `createVillaSkyMaterial`＋ACESFilmic 後段のハッシュディザリング |
| 葉の頂点風揺れ (`bend`) と太陽逆光透過表現 (`id==7`) | `render.js` L62-65, L162-166 | `enhanceFoliageMaterial`（InstancedMesh 対応） |
| 静的シャドウマップのイベント時焼き込み | `render.js` L330-335 | `renderer.shadowMap.autoUpdate = false`＋`bakeStaticShadows()` |
| 階段蹴込みの間接照明・チークルーバー・リゾートラウンジャー・ランタン造形 | `world.js` L61-63, L135-138, L239-290 | West Belvedere 階段・Origin Gate/Sky Garden パーゴラ・展望ラウンジャー＆ランタン |
| マテリアル別ジオメトリバッチング | `world.js` L17-32, L374-382 | `optimizeWorldBMode()` による空間セル別静的メッシュ統合 |

---

## 3. 性能配慮（BENCHMARK001「B Optimized」適用）

`BENCHMARK001-REPORT.md` の結論「B Optimized採用」に従い、視覚品質向上と同時に描画負荷を大幅削減した。

1. **空間セル別・静的メッシュバッチング (`optimizeWorldBMode`)**:
   - 非対話・非アニメーションの不透明静的メッシュを 28m 空間セル×マテリアル単位で単一のインデックス付き `BufferGeometry` へ自動統合（フラスタムカリングを維持）。
   - **実測（Node モック検証）**: 静的候補 **1,346 メッシュ**のうち **1,251 メッシュを 101 バッチへ統合**（静的 draw call を **1,150 削減**）。
2. **GPU インスタンス化の徹底**:
   - 新設のガーデンランタン（17基×3パーツ）、展望ベンチ（6基×3パーツ）、Origin Gate 天井ルーバー（26本）、Sky Garden / West Belvedere パーゴラルーバー（計23本）を全て `THREE.InstancedMesh` 化。
3. **動的ポイントライト・プーリング (`updatePooledRoomLights`)**:
   - `WORLD_MANIFEST.lights.rooms` の全 13 室ライト定義を保持したまま、GPU 側の実ライトを **6 基のプール**に集約（カメラ最近傍 6 基を距離フェード付きで動的割当）。全シーンのライト数を **16 → 9** に削減し、シェーダー再コンパイルなしで全ピクセルの光源ループ計算を半減。
4. **影・反射・CPU アニメーションの品質段階化＆距離カリング**:
   - 太陽シャドウマップは静的焼き込み（毎フレーム影パス 0ms）、LOW 品質では影・平面反射・装飾メッシュを自動無効化。
   - 滝ミスト/飛沫、雲海、Sound of Life 波形バー、Beyond Reality 瞬き星群の CPU バッファ更新を現在エリア・カメラ距離でカリング。
   - `#gfx-status` および `KIZUNA_WORLD_ENGINE.getState()` に `drawCalls` / `triangles` / `batchStats` を追加公開。
5. **資産サイズ・初期転送量**:
   - 外部バイナリアセット追加は **0 ファイル**。`museum/` 全体 **8.4MB**（上限 200MB に対し 4.2%）、`museum/index.html` は約 302KB → 352KB（+50KB）に抑制。

---

## 4. 検証結果と未達・未検証の明記

### 検証済み項目
- **JS 構文検証**: `museum/index.html` のインラインスクリプトを抽出し `node --check` で構文エラー **0 件** を確認（`FINAL_NODE_CHECK_OK`）。
- **Node 実行＆回帰テスト**: 実 `three.min.js`＋全 OBJ アセット（`sculpture.js`, `bench.js`, `brass_vase_01.js`, `modern_ceiling_lamp_01.js`, `potted_plant_04.js`, `bamboo.js`）を読み込んだモック DOM 環境で全ワールド構築・バッチング・衝突・移動ループを実行し以下を確認:
  - 7 エリア / 11 展示 / 11 作品 / 6 施設のマニフェスト整合性および全スポーン安全性。
  - 全 16 地点（入口・4回廊・各展示室・Origin Bridge・Sky Garden・West Belvedere 階段入口/中段/上段/デッキ）の通行可能性。
  - 階段昇降および水上ブリッジでの `player.y` 動的追従（West Belvedere: 麓 `0.000` → 中段 `0.540` → デッキ `1.080` → 降下 `0.000`、Origin Bridge: `0.220`）。
  - 4 画質プリセット（`low`/`medium`/`high`/`auto`）および 4 カメラモード（`first`/`third`/`overview`/`free`）切替時の例外 0 件。
  - `THREE.ShaderLib.standard` に対する `onBeforeCompile` 注入検証（建築 37 マテリアル・植物 12 マテリアルすべてでアンカー置換成功、未置換プレースホルダ 0 件）。

### 未達・未検証項目（明記）
- **実ブラウザ / 実 GPU 上での WebGL シェーダーコンパイルおよび目視・スクリーンショット確認**: 本作業環境ではヘッドレスブラウザによる WebGL 描画確認を行っていないため、GLSL の実 GPU コンパイル警告・視覚バランス（露出・コースティクス強度・平面反射の向き/歪み・影バイアス）の実画面検証は **未実施**。
- **実機パフォーマンス（実 GPU / スマホ端末での FPS・VRAM・初回読込時間）**: 実ブラウザ上のフレームレート計測および `AUTO` 品質自動切替の実機挙動は **未計測**。
- **実ブラウザ上の操作・UI・音声**: 実タッチデバイスでの仮想ジョイスティック／マルチタッチ、フルスクリーン API、Web Audio API（BGM・環境音）、YouTube 外部リンクモーダルの実ブラウザ動作は **未検証**。
