# 自然会話でも、絶対IGの上位60%を残すと原音の文字起こしに近づくか

**前回首位の60%は +0.17 ppで5位。今回首位の80%は +1.07 pp。**

ANN144の自然会話30秒×10区間を無作為に選び、白色雑音 −5 dBで20条件を比較。**擬似参照CER**は原音の自動文字起こし（Kotoba Whisper v2.2）との文字単位の不一致率です。

<div class="ann144-cards">
<section class="ann144-answer">
<h2>前回首位の絶対IG・セル数60%</h2>
<p class="ann144-result">+0.17 <small>pp</small> <span>20条件中5位</span></p>
<p>混合音の平均擬似参照CERは <strong>92.22% → 92.05%</strong>。改善4・同値1・悪化5／10区間、95%区間は <strong>−1.52〜+2.04 pp</strong>。全有効セルの <strong>60.00%</strong>（6割）を残しました。</p>
</section>
<section class="ann144-answer top-result">
<h2>今回首位の絶対IG・セル数80%</h2>
<p class="ann144-result">+1.07 <small>pp</small> <span>20条件中1位</span></p>
<p>平均擬似参照CERは <strong>92.22% → 91.15%</strong>。改善6・同値2・悪化2／10区間、95%区間は <strong>−0.04〜+2.29 pp</strong>。全有効セルの <strong>80.00%</strong>（8割）を残し、60%条件より <strong>+0.90 pp</strong> 改善しました（95%区間 −0.49〜+2.15 pp）。</p>
</section>
</div>

60%条件の平均改善は小さく、悪化した区間が改善した区間より1つ多くありました。80%条件は平均で最も改善しましたが、混合音との差の95%区間はゼロを含みます。

**2026-12-15 実験完了・独立検算合格** · 共通10/10区間 · 有効200/200条件・30/30対照 · IG品質合格5/10区間

## 前回のJSUTとの比較

| 実験 | 録音 | 採点の参照 | 共通単位 | 絶対IG・セル数60% | 実験内の首位 |
| --- | --- | --- | ---: | --- | --- |
| [前回のJSUT実験](../../../../../ASR/whisper_ig_reconstruction/notes/research_hub/stft-ig-sweep.html) | 読み上げ音声 | JSUT付属の正解文（CER） | 10発話 | 1位、+7.44 pp、改善7/10 | 絶対IG・セル数60%、+7.44 pp |
| 今回のANN144実験 | 同一録音内の自然会話 | Kotoba Whisper v2.2の自動文字起こし（擬似参照CER） | 10区間 | 5位、+0.17 pp、改善4/10 | 絶対IG・セル数80%、+1.07 pp |

両実験の数値は、それぞれの混合音を基準にした改善幅です。参照文と収録条件が異なるため、実験間では改善の方向や順位を記述的に比べます。

## 混合音から採点まで

<figure class="sweep-figure">
<ol class="sweep-steps ann144-flow">
<li><strong>原音＋追加白色雑音</strong><br>録音全体と追加雑音の電力比 −5 dBで混合音を作る。</li>
<li><strong>Whisper large-v3</strong><br>混合音を認識し、本文のトークン列を固定する。</li>
<li><strong>STFT振幅IG</strong><br>振幅ゼロから混合音の振幅まで、位相を固定してスコアの勾配を積分する。</li>
<li><strong>セル選択 → 逆STFT</strong><br>上位セルを残し、混合位相で30秒の音声へ戻す。</li>
<li><strong>Reazon CTCで認識</strong><br>保存波形を読み戻し、greedy復号する。</li>
<li><strong>採点専用の固定参照と照合</strong><br>原音のKotoba自動文字起こしを使い、置換・削除・挿入を数える。</li>
</ol>
<figcaption>図1．候補197区間から無作為抽出した10区間を対象に、区間ごとに固定した1枚のIGを全20条件で共有した。−5 dBの原音側の電力には、録音時点の背景音も含まれ得る。</figcaption>
</figure>

1セルは**周波数ビン1個×時間フレーム1個**です。16 kHz、FFT長400、周期Hann窓400サンプル、ホップ160サンプルで、有効セル数は1区間あたり **201×3,000＝603,000** です。中心が30秒ちょうどの末端フレームは保持し、選択および保持率の計算から外しました。IGで使うスコアは、固定した本文トークンの平均対数確率です。

| 符号 | 候補 | 累積寄与率指定の分母 | セル数指定の分母 |
| --- | --- | --- | --- |
| 絶対IG（abs） | 全有効セル | 候補の絶対IGの総和 | 全有効セル数 |
| 正IG（pos） | IG > 0の有効セル | 候補の正IGの総和 | 正のIGを持つセル数 |

累積寄与率指定は上位から重みを足して指定率に達する最小の個数、セル数指定は候補数に指定率を掛けて切り捨てた個数を選びます。**説明例**として有効100セルのうち正のIGが40個なら、セル数60%指定で絶対IGは60個、正IGは24個を残します。全有効セルに対する実保持率はそれぞれ60%と24%です。

## 指定率と実際に残ったセルの割合

擬似参照CERは日本語表記を正規化した後の **（置換数＋削除数＋挿入数）÷擬似参照の文字数** を百分率で表示します。改善幅は、区間ごとに **100 ×（基準CERの比率 − 条件CERの比率）**。単位はポイント（pp）で、正が改善です。基準には混合音と絶対IG・セル数60%を用います。平均は区間を等重みとし、95%区間は区間単位の対応ブートストラップ20,000回（seed 42）の2.5・97.5百分位です。

<!-- ann144-generated:charts:start -->

<figure class="sweep-figure ann144-plot" aria-label="図2 指定率と擬似参照CER改善幅。数値は一覧表を参照">
<p class="sweep-key"><strong>混合音からの平均擬似参照CER改善幅（pp）</strong> · 共通10区間 · 縦線は95%区間<br><span class="sweep-abs">● 絶対IG</span>　<span class="sweep-pos">◆ 正IG</span>　破線は改善ゼロ · 破線の輪は従来60% · 実線の輪は今回首位</p>
<div class="sweep-panels">
<div><h3>累積寄与率指定</h3><div class="sweep-chart" aria-hidden="true">
<span class="sweep-y" style="--y:100.0000%"><span>-10</span></span>
<span class="sweep-y" style="--y:85.7143%"><span>-8</span></span>
<span class="sweep-y" style="--y:71.4286%"><span>-6</span></span>
<span class="sweep-y" style="--y:57.1429%"><span>-4</span></span>
<span class="sweep-y" style="--y:42.8571%"><span>-2</span></span>
<span class="sweep-y zero" style="--y:28.5714%"><span>0</span></span>
<span class="sweep-y" style="--y:14.2857%"><span>2</span></span>
<span class="sweep-y" style="--y:0.0000%"><span>4</span></span>
<span class="sweep-x" style="--x:7.0000%">60</span>
<span class="sweep-x" style="--x:31.5714%">70</span>
<span class="sweep-x" style="--x:56.1429%">80</span>
<span class="sweep-x" style="--x:80.7143%">90</span>
<span class="sweep-x" style="--x:93.0000%">95</span>
<span class="sweep-ci sweep-abs" style="--x:5.4000%;--top:55.7727%;--height:34.9124%"></span>
<span class="sweep-point sweep-abs" style="--x:5.4000%;--y:73.6316%" title="abs_mass_60　7.84%保持、−6.31 pp"></span>
<span class="sweep-line sweep-abs" style="clip-path:polygon(5.4000% 73.3316%,29.9714% 70.4268%,29.9714% 71.0268%,5.4000% 73.9316%)"></span>
<span class="sweep-ci sweep-abs" style="--x:29.9714%;--top:53.7465%;--height:33.9818%"></span>
<span class="sweep-point sweep-abs" style="--x:29.9714%;--y:70.7268%" title="abs_mass_70　12.75%保持、−5.90 pp"></span>
<span class="sweep-line sweep-abs" style="clip-path:polygon(29.9714% 70.4268%,54.5429% 74.7995%,54.5429% 75.3995%,29.9714% 71.0268%)"></span>
<span class="sweep-ci sweep-abs" style="--x:54.5429%;--top:60.4910%;--height:29.6876%"></span>
<span class="sweep-point sweep-abs" style="--x:54.5429%;--y:75.0995%" title="abs_mass_80　20.72%保持、−6.51 pp"></span>
<span class="sweep-line sweep-abs" style="clip-path:polygon(54.5429% 74.7995%,79.1143% 63.8821%,79.1143% 64.4821%,54.5429% 75.3995%)"></span>
<span class="sweep-ci sweep-abs" style="--x:79.1143%;--top:47.8203%;--height:34.2650%"></span>
<span class="sweep-point sweep-abs" style="--x:79.1143%;--y:64.1821%" title="abs_mass_90　35.28%保持、−4.99 pp"></span>
<span class="sweep-line sweep-abs" style="clip-path:polygon(79.1143% 63.8821%,91.4000% 40.8597%,91.4000% 41.4597%,79.1143% 64.4821%)"></span>
<span class="sweep-ci sweep-abs" style="--x:91.4000%;--top:20.5937%;--height:41.0870%"></span>
<span class="sweep-point sweep-abs" style="--x:91.4000%;--y:41.1597%" title="abs_mass_95　48.98%保持、−1.76 pp"></span>
<span class="sweep-ci sweep-pos" style="--x:8.6000%;--top:51.1395%;--height:23.5603%"></span>
<span class="sweep-point sweep-pos diamond" style="--x:8.6000%;--y:63.1760%" title="pos_mass_60　3.76%保持、−4.84 pp"></span>
<span class="sweep-line sweep-pos" style="clip-path:polygon(8.6000% 62.8760%,33.1714% 64.8063%,33.1714% 65.4063%,8.6000% 63.4760%)"></span>
<span class="sweep-ci sweep-pos" style="--x:33.1714%;--top:51.3747%;--height:28.0557%"></span>
<span class="sweep-point sweep-pos diamond" style="--x:33.1714%;--y:65.1063%" title="pos_mass_70　6.16%保持、−5.11 pp"></span>
<span class="sweep-line sweep-pos" style="clip-path:polygon(33.1714% 64.8063%,57.7429% 57.9884%,57.7429% 58.5884%,33.1714% 65.4063%)"></span>
<span class="sweep-ci sweep-pos" style="--x:57.7429%;--top:36.1727%;--height:40.9610%"></span>
<span class="sweep-point sweep-pos diamond" style="--x:57.7429%;--y:58.2884%" title="pos_mass_80　10.10%保持、−4.16 pp"></span>
<span class="sweep-line sweep-pos" style="clip-path:polygon(57.7429% 57.9884%,82.3143% 70.5551%,82.3143% 71.1551%,57.7429% 58.5884%)"></span>
<span class="sweep-ci sweep-pos" style="--x:82.3143%;--top:56.2124%;--height:29.5069%"></span>
<span class="sweep-point sweep-pos diamond" style="--x:82.3143%;--y:70.8551%" title="pos_mass_90　17.36%保持、−5.92 pp"></span>
<span class="sweep-line sweep-pos" style="clip-path:polygon(82.3143% 70.5551%,94.6000% 79.1149%,94.6000% 79.7149%,82.3143% 71.1551%)"></span>
<span class="sweep-ci sweep-pos" style="--x:94.6000%;--top:65.7306%;--height:26.9713%"></span>
<span class="sweep-point sweep-pos diamond" style="--x:94.6000%;--y:79.4149%" title="pos_mass_95　24.22%保持、−7.12 pp"></span>
</div><p class="sweep-axis">指定率（%）</p></div>
<div><h3>候補セル数指定</h3><div class="sweep-chart" aria-hidden="true">
<span class="sweep-y" style="--y:100.0000%"><span>-10</span></span>
<span class="sweep-y" style="--y:85.7143%"><span>-8</span></span>
<span class="sweep-y" style="--y:71.4286%"><span>-6</span></span>
<span class="sweep-y" style="--y:57.1429%"><span>-4</span></span>
<span class="sweep-y" style="--y:42.8571%"><span>-2</span></span>
<span class="sweep-y zero" style="--y:28.5714%"><span>0</span></span>
<span class="sweep-y" style="--y:14.2857%"><span>2</span></span>
<span class="sweep-y" style="--y:0.0000%"><span>4</span></span>
<span class="sweep-x" style="--x:7.0000%">60</span>
<span class="sweep-x" style="--x:31.5714%">70</span>
<span class="sweep-x" style="--x:56.1429%">80</span>
<span class="sweep-x" style="--x:80.7143%">90</span>
<span class="sweep-x" style="--x:93.0000%">95</span>
<span class="sweep-ci sweep-abs" style="--x:5.4000%;--top:14.0286%;--height:25.4225%"></span>
<span class="sweep-point sweep-abs legacy" style="--x:5.4000%;--y:27.3316%" title="abs_count_60　60.00%保持、+0.17 pp"></span>
<span class="sweep-line sweep-abs" style="clip-path:polygon(5.4000% 27.0316%,29.9714% 21.7346%,29.9714% 22.3346%,5.4000% 27.6316%)"></span>
<span class="sweep-ci sweep-abs" style="--x:29.9714%;--top:10.1983%;--height:22.7298%"></span>
<span class="sweep-point sweep-abs" style="--x:29.9714%;--y:22.0346%" title="abs_count_70　70.00%保持、+0.92 pp"></span>
<span class="sweep-line sweep-abs" style="clip-path:polygon(29.9714% 21.7346%,54.5429% 20.6007%,54.5429% 21.2007%,29.9714% 22.3346%)"></span>
<span class="sweep-ci sweep-abs" style="--x:54.5429%;--top:12.2321%;--height:16.6121%"></span>
<span class="sweep-point sweep-abs best" style="--x:54.5429%;--y:20.9007%" title="abs_count_80　80.00%保持、+1.07 pp"></span>
<span class="sweep-line sweep-abs" style="clip-path:polygon(54.5429% 20.6007%,79.1143% 23.4200%,79.1143% 24.0200%,54.5429% 21.2007%)"></span>
<span class="sweep-ci sweep-abs" style="--x:79.1143%;--top:18.9821%;--height:9.2756%"></span>
<span class="sweep-point sweep-abs" style="--x:79.1143%;--y:23.7200%" title="abs_count_90　90.00%保持、+0.68 pp"></span>
<span class="sweep-line sweep-abs" style="clip-path:polygon(79.1143% 23.4200%,91.4000% 26.0696%,91.4000% 26.6696%,79.1143% 24.0200%)"></span>
<span class="sweep-ci sweep-abs" style="--x:91.4000%;--top:22.1989%;--height:7.4077%"></span>
<span class="sweep-point sweep-abs" style="--x:91.4000%;--y:26.3696%" title="abs_count_95　95.00%保持、+0.31 pp"></span>
<span class="sweep-ci sweep-pos" style="--x:8.6000%;--top:65.9704%;--height:27.7475%"></span>
<span class="sweep-point sweep-pos diamond" style="--x:8.6000%;--y:80.0102%" title="pos_count_60　29.93%保持、−7.20 pp"></span>
<span class="sweep-line sweep-pos" style="clip-path:polygon(8.6000% 79.7102%,33.1714% 80.8261%,33.1714% 81.4261%,8.6000% 80.3102%)"></span>
<span class="sweep-ci sweep-pos" style="--x:33.1714%;--top:66.6684%;--height:28.2861%"></span>
<span class="sweep-point sweep-pos diamond" style="--x:33.1714%;--y:81.1261%" title="pos_count_70　34.91%保持、−7.36 pp"></span>
<span class="sweep-line sweep-pos" style="clip-path:polygon(33.1714% 80.8261%,57.7429% 80.9265%,57.7429% 81.5265%,33.1714% 81.4261%)"></span>
<span class="sweep-ci sweep-pos" style="--x:57.7429%;--top:66.5567%;--height:28.8094%"></span>
<span class="sweep-point sweep-pos diamond" style="--x:57.7429%;--y:81.2265%" title="pos_count_80　39.90%保持、−7.37 pp"></span>
<span class="sweep-line sweep-pos" style="clip-path:polygon(57.7429% 80.9265%,82.3143% 79.4688%,82.3143% 80.0688%,57.7429% 81.5265%)"></span>
<span class="sweep-ci sweep-pos" style="--x:82.3143%;--top:64.6742%;--height:29.9298%"></span>
<span class="sweep-point sweep-pos diamond" style="--x:82.3143%;--y:79.7688%" title="pos_count_90　44.89%保持、−7.17 pp"></span>
<span class="sweep-line sweep-pos" style="clip-path:polygon(82.3143% 79.4688%,94.6000% 79.4688%,94.6000% 80.0688%,82.3143% 80.0688%)"></span>
<span class="sweep-ci sweep-pos" style="--x:94.6000%;--top:64.6742%;--height:29.9298%"></span>
<span class="sweep-point sweep-pos diamond" style="--x:94.6000%;--y:79.7688%" title="pos_count_95　47.38%保持、−7.17 pp"></span>
</div><p class="sweep-axis">指定率（%）</p></div>
</div>
<figcaption>図2．絶対IGのセル数指定は60〜95%の全5条件で平均改善が正となり、80%が +1.07 ppで最大。累積寄与率指定で最も高い絶対IG・95%は −1.76 ppだった。</figcaption></figure>
<figure class="sweep-figure ann144-plot" aria-label="図3 実保持率と擬似参照CER改善幅。数値は一覧表を参照">
<p class="sweep-key"><strong>混合音からの平均擬似参照CER改善幅（pp）</strong> · 共通10区間<br><span class="sweep-abs">○/● 絶対IG</span>　<span class="sweep-pos">◇/◆ 正IG</span>　白抜き＝累積 · 塗りつぶし＝セル数 · 横の数字＝指定率（%）</p>
<div class="sweep-chart scatter" aria-hidden="true">
<span class="sweep-y" style="--y:100.0000%"><span>-8</span></span>
<span class="sweep-y" style="--y:80.0000%"><span>-6</span></span>
<span class="sweep-y" style="--y:60.0000%"><span>-4</span></span>
<span class="sweep-y" style="--y:40.0000%"><span>-2</span></span>
<span class="sweep-y zero" style="--y:20.0000%"><span>0</span></span>
<span class="sweep-y" style="--y:0.0000%"><span>2</span></span>
<span class="sweep-x" style="--x:0.0000%">0</span>
<span class="sweep-x" style="--x:20.0000%">20</span>
<span class="sweep-x" style="--x:40.0000%">40</span>
<span class="sweep-x" style="--x:60.0000%">60</span>
<span class="sweep-x" style="--x:80.0000%">80</span>
<span class="sweep-x" style="--x:100.0000%">100</span>
<span class="sweep-point sweep-abs mass" style="--x:7.8412%;--y:83.0842%" title="abs_mass_60　7.84%保持、−6.31 pp"></span>
<span class="sweep-label sweep-abs" style="--x:7.8412%;--y:83.0842%;--dx:-11px;--dy:4px">60</span>
<span class="sweep-point sweep-abs mass" style="--x:12.7541%;--y:79.0176%" title="abs_mass_70　12.75%保持、−5.90 pp"></span>
<span class="sweep-label sweep-abs" style="--x:12.7541%;--y:79.0176%;--dx:0px;--dy:-16px">70</span>
<span class="sweep-point sweep-abs mass" style="--x:20.7248%;--y:85.1393%" title="abs_mass_80　20.72%保持、−6.51 pp"></span>
<span class="sweep-label sweep-abs" style="--x:20.7248%;--y:85.1393%;--dx:4px;--dy:3px">80</span>
<span class="sweep-point sweep-abs mass" style="--x:35.2802%;--y:69.8549%" title="abs_mass_90　35.28%保持、−4.99 pp"></span>
<span class="sweep-label sweep-abs" style="--x:35.2802%;--y:69.8549%;--dx:5px;--dy:-13px">90</span>
<span class="sweep-point sweep-abs mass" style="--x:48.9830%;--y:37.6236%" title="abs_mass_95　48.98%保持、−1.76 pp"></span>
<span class="sweep-label sweep-abs" style="--x:48.9830%;--y:37.6236%;--dx:5px;--dy:-12px">95</span>
<span class="sweep-point sweep-abs legacy" style="--x:60.0000%;--y:18.2643%" title="abs_count_60　60.00%保持、+0.17 pp"></span>
<span class="sweep-label sweep-abs" style="--x:60.0000%;--y:18.2643%;--dx:-8px;--dy:7px">60</span>
<span class="sweep-point sweep-abs" style="--x:70.0000%;--y:10.8484%" title="abs_count_70　70.00%保持、+0.92 pp"></span>
<span class="sweep-label sweep-abs" style="--x:70.0000%;--y:10.8484%;--dx:-10px;--dy:-17px">70</span>
<span class="sweep-point sweep-abs best" style="--x:80.0000%;--y:9.2609%" title="abs_count_80　80.00%保持、+1.07 pp"></span>
<span class="sweep-label sweep-abs" style="--x:80.0000%;--y:9.2609%;--dx:-6px;--dy:8px">80</span>
<span class="sweep-point sweep-abs" style="--x:90.0000%;--y:13.2080%" title="abs_count_90　90.00%保持、+0.68 pp"></span>
<span class="sweep-label sweep-abs" style="--x:90.0000%;--y:13.2080%;--dx:-7px;--dy:-18px">90</span>
<span class="sweep-point sweep-abs" style="--x:95.0000%;--y:16.9174%" title="abs_count_95　95.00%保持、+0.31 pp"></span>
<span class="sweep-label sweep-abs" style="--x:95.0000%;--y:16.9174%;--dx:-3px;--dy:6px">95</span>
<span class="sweep-point sweep-pos diamond mass" style="--x:3.7553%;--y:68.4465%" title="pos_mass_60　3.76%保持、−4.84 pp"></span>
<span class="sweep-label sweep-pos" style="--x:3.7553%;--y:68.4465%;--dx:-7px;--dy:-16px">60</span>
<span class="sweep-point sweep-pos diamond mass" style="--x:6.1606%;--y:71.1488%" title="pos_mass_70　6.16%保持、−5.11 pp"></span>
<span class="sweep-label sweep-pos" style="--x:6.1606%;--y:71.1488%;--dx:6px;--dy:3px">70</span>
<span class="sweep-point sweep-pos diamond mass" style="--x:10.0981%;--y:61.6037%" title="pos_mass_80　10.10%保持、−4.16 pp"></span>
<span class="sweep-label sweep-pos" style="--x:10.0981%;--y:61.6037%;--dx:5px;--dy:-15px">80</span>
<span class="sweep-point sweep-pos diamond mass" style="--x:17.3552%;--y:79.1971%" title="pos_mass_90　17.36%保持、−5.92 pp"></span>
<span class="sweep-label sweep-pos" style="--x:17.3552%;--y:79.1971%;--dx:1px;--dy:-15px">90</span>
<span class="sweep-point sweep-pos diamond mass" style="--x:24.2239%;--y:91.1809%" title="pos_mass_95　24.22%保持、−7.12 pp"></span>
<span class="sweep-label sweep-pos" style="--x:24.2239%;--y:91.1809%;--dx:4px;--dy:5px">95</span>
<span class="sweep-point sweep-pos diamond" style="--x:29.9255%;--y:92.0142%" title="pos_count_60　29.93%保持、−7.20 pp"></span>
<span class="sweep-label sweep-pos" style="--x:29.9255%;--y:92.0142%;--dx:-2px;--dy:-17px">60</span>
<span class="sweep-point sweep-pos diamond" style="--x:34.9131%;--y:93.5766%" title="pos_count_70　34.91%保持、−7.36 pp"></span>
<span class="sweep-label sweep-pos" style="--x:34.9131%;--y:93.5766%;--dx:-5px;--dy:8px">70</span>
<span class="sweep-point sweep-pos diamond" style="--x:39.9007%;--y:93.7171%" title="pos_count_80　39.90%保持、−7.37 pp"></span>
<span class="sweep-label sweep-pos" style="--x:39.9007%;--y:93.7171%;--dx:-8px;--dy:-18px">80</span>
<span class="sweep-point sweep-pos diamond" style="--x:44.8883%;--y:91.6763%" title="pos_count_90　44.89%保持、−7.17 pp"></span>
<span class="sweep-label sweep-pos" style="--x:44.8883%;--y:91.6763%;--dx:-9px;--dy:8px">90</span>
<span class="sweep-point sweep-pos diamond" style="--x:47.3821%;--y:91.6763%" title="pos_count_95　47.38%保持、−7.17 pp"></span>
<span class="sweep-label sweep-pos" style="--x:47.3821%;--y:91.6763%;--dx:8px;--dy:-12px">95</span>
</div><p class="sweep-axis">全有効セルに対する平均実保持率（%）</p>
<figcaption>図3．同じ80%指定でも実保持率は10.10〜80.00%に広がり、平均改善が正だった5条件は全有効セルの60〜95%を残していた。</figcaption></figure>

<!-- ann144-generated:charts:end -->

## 20条件の一覧

「実保持率」は全有効セルが分母です。「実累積寄与率」は符号ごとの候補内の寄与総和が分母です。同順位は丸め前の平均改善幅が同じ条件です。表は横スクロールできます。

<!-- ann144-generated:tables:start -->

| 順位 | 条件ID | 日本語名 | 指定率 | 実保持率 | 実累積寄与率 | 平均擬似参照CER | 混合音から（pp） | 同 95%区間（pp） | 従来60%から（pp） | 改善/同値/悪化 | 共通 n |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | <code>abs_count_80</code> | 絶対IG・セル数 | 80% | 80.00% | 99.49% | 91.15% | +1.07 | −0.04〜+2.29 | +0.90 | 6/2/2 | 10 |
| 2 | <code>abs_count_70</code> | 絶対IG・セル数 | 70% | 70.00% | 98.67% | 91.31% | +0.92 | −0.61〜+2.57 | +0.74 | 5/1/4 | 10 |
| 3 | <code>abs_count_90</code> | 絶対IG・セル数 | 90% | 90.00% | 99.89% | 91.54% | +0.68 | +0.04〜+1.34 | +0.51 | 5/4/1 | 10 |
| 4 | <code>abs_count_95</code> | 絶対IG・セル数 | 95% | 95.00% | 99.98% | 91.91% | +0.31 | −0.14〜+0.89 | +0.13 | 2/7/1 | 10 |
| 5 | <code>abs_count_60</code> | 絶対IG・セル数 | 60% | 60.00% | 97.28% | 92.05% | +0.17 | −1.52〜+2.04 | 0.00 | 4/1/5 | 10 |
| 6 | <code>abs_mass_95</code> | 絶対IG・累積 | 95% | 48.98% | 95.00% | 93.98% | −1.76 | −4.64〜+1.12 | −1.94 | 3/0/7 | 10 |
| 7 | <code>pos_mass_80</code> | 正IG・累積 | 80% | 10.10% | 80.00% | 96.38% | −4.16 | −6.80〜−1.06 | −4.33 | 1/0/9 | 10 |
| 8 | <code>pos_mass_60</code> | 正IG・累積 | 60% | 3.76% | 60.00% | 97.07% | −4.84 | −6.46〜−3.16 | −5.02 | 0/1/9 | 10 |
| 9 | <code>abs_mass_90</code> | 絶対IG・累積 | 90% | 35.28% | 90.00% | 97.21% | −4.99 | −7.49〜−2.69 | −5.16 | 0/0/10 | 10 |
| 10 | <code>pos_mass_70</code> | 正IG・累積 | 70% | 6.16% | 70.00% | 97.34% | −5.11 | −7.12〜−3.19 | −5.29 | 0/0/10 | 10 |
| 11 | <code>abs_mass_70</code> | 絶対IG・累積 | 70% | 12.75% | 70.00% | 98.12% | −5.90 | −8.28〜−3.52 | −6.08 | 1/0/9 | 10 |
| 12 | <code>pos_mass_90</code> | 正IG・累積 | 90% | 17.36% | 90.00% | 98.14% | −5.92 | −8.00〜−3.87 | −6.09 | 0/1/9 | 10 |
| 13 | <code>abs_mass_60</code> | 絶対IG・累積 | 60% | 7.84% | 60.00% | 98.53% | −6.31 | −8.70〜−3.81 | −6.48 | 0/1/9 | 10 |
| 14 | <code>abs_mass_80</code> | 絶対IG・累積 | 80% | 20.72% | 80.00% | 98.74% | −6.51 | −8.63〜−4.47 | −6.69 | 0/0/10 | 10 |
| 15 | <code>pos_mass_95</code> | 正IG・累積 | 95% | 24.22% | 95.00% | 99.34% | −7.12 | −8.98〜−5.20 | −7.29 | 0/0/10 | 10 |
| 16 | <code>pos_count_90</code> | 正IG・セル数 | 90% | 44.89% | 99.89% | 99.39% | −7.17 | −9.24〜−5.05 | −7.34 | 0/0/10 | 10 |
| 16 | <code>pos_count_95</code> | 正IG・セル数 | 95% | 47.38% | 99.98% | 99.39% | −7.17 | −9.24〜−5.05 | −7.34 | 0/0/10 | 10 |
| 18 | <code>pos_count_60</code> | 正IG・セル数 | 60% | 29.93% | 97.34% | 99.42% | −7.20 | −9.12〜−5.24 | −7.37 | 0/0/10 | 10 |
| 19 | <code>pos_count_70</code> | 正IG・セル数 | 70% | 34.91% | 98.69% | 99.58% | −7.36 | −9.29〜−5.33 | −7.53 | 0/0/10 | 10 |
| 20 | <code>pos_count_80</code> | 正IG・セル数 | 80% | 39.90% | 99.49% | 99.59% | −7.37 | −9.35〜−5.32 | −7.55 | 0/0/10 | 10 |

### 3対照と品質の内訳

| 対照 | 共通10区間の平均擬似参照CER | 品質合格5区間の平均擬似参照CER |
| --- | ---: | ---: |
| 原音 | 68.69%（n=10） | 63.79%（n=5） |
| 混合音 | 92.22%（n=10） | 91.00%（n=5） |
| 全保持の再構成音 | 92.22%（n=10） | 91.00%（n=5） |

IG品質は合格5区間（128点で1区間、256点で1区間、512点で1区間、1024点で2区間）、未達5区間。全34積分試行で有効な符号付きIGが得られました。条件・対照の処理失敗、採点欠測、未定義マスクはいずれも0件です。条件別の有効ペア集計は、両基準とも各条件10区間のため主比較と一致します。

### 原音・追加雑音の電力保持率と品質合格のみの順位

電力保持率は、各成分の有効セル上のSTFT電力総和を分母とした比率です。主比較の平均（最小〜最大）を示します。品質合格のみは混合音からの平均改善幅で並べ替えた順位です。

| 条件ID | 原音電力保持率 | 追加雑音電力保持率 | 品質合格のみ順位 | 同 平均擬似参照CER | 同 改善幅（pp） | 同 95%区間（pp） | 同 n |
| --- | --- | --- | ---: | ---: | ---: | --- | ---: |
| <code>abs_count_90</code> | 99.04%（98.45%〜99.42%） | 95.83%（95.64%〜95.98%） | 1 | 90.32% | +0.68 | −0.40〜+1.88 | 5 |
| <code>abs_count_95</code> | 99.56%（99.27%〜99.69%） | 98.15%（98.05%〜98.24%） | 2 | 90.50% | +0.50 | 0.00〜+1.50 | 5 |
| <code>abs_count_80</code> | 97.79%（96.53%〜98.68%） | 90.12%（89.59%〜90.31%） | 3 | 90.70% | +0.30 | −1.16〜+1.75 | 5 |
| <code>abs_count_70</code> | 96.21%（94.03%〜97.64%） | 83.11%（82.04%〜83.37%） | 4 | 91.28% | −0.28 | −1.84〜+2.41 | 5 |
| <code>abs_count_60</code> | 94.23%（91.14%〜96.26%） | 74.91%（73.34%〜75.56%） | 5 | 92.64% | −1.65 | −2.84〜+0.10 | 5 |
| <code>abs_mass_95</code> | 91.47%（85.90%〜93.63%） | 64.30%（55.42%〜74.31%） | 6 | 94.47% | −3.47 | −7.91〜+0.35 | 5 |
| <code>pos_mass_60</code> | 32.73%（26.05%〜40.60%） | 5.82%（4.35%〜10.63%） | 7 | 96.42% | −5.42 | −7.97〜−2.34 | 5 |
| <code>abs_mass_90</code> | 86.57%（78.42%〜89.49%） | 49.34%（40.04%〜62.20%） | 8 | 97.07% | −6.08 | −10.13〜−2.03 | 5 |
| <code>pos_mass_80</code> | 42.77%（34.78%〜47.84%） | 14.88%（11.42%〜22.33%） | 9 | 97.96% | −6.97 | −9.34〜−4.86 | 5 |
| <code>pos_mass_70</code> | 38.04%（30.35%〜43.90%） | 9.38%（7.06%〜15.72%） | 10 | 98.47% | −7.47 | −9.68〜−5.11 | 5 |
| <code>pos_mass_90</code> | 47.31%（40.17%〜52.74%） | 24.01%（19.41%〜31.21%） | 10 | 98.47% | −7.47 | −9.68〜−5.11 | 5 |
| <code>abs_mass_70</code> | 68.86%（57.90%〜76.22%） | 19.82%（15.00%〜31.83%） | 12 | 98.76% | −7.77 | −10.97〜−4.18 | 5 |
| <code>pos_mass_95</code> | 49.85%（43.98%〜55.25%） | 31.51%（27.04%〜37.38%） | 13 | 98.97% | −7.97 | −10.18〜−5.60 | 5 |
| <code>abs_mass_80</code> | 77.74%（67.39%〜82.17%） | 31.00%（23.83%〜44.78%） | 14 | 99.10% | −8.10 | −10.97〜−5.20 | 5 |
| <code>abs_mass_60</code> | 59.05%（49.02%〜69.87%） | 12.47%（9.50%〜21.78%） | 15 | 99.13% | −8.13 | −10.56〜−4.79 | 5 |
| <code>pos_count_60</code> | 51.31%（45.25%〜56.64%） | 37.00%（35.95%〜38.27%） | 16 | 99.14% | −8.14 | −10.34〜−5.77 | 5 |
| <code>pos_count_70</code> | 52.31%（46.77%〜57.42%） | 41.06%（39.96%〜42.35%） | 17 | 99.45% | −8.45 | −10.62〜−5.86 | 5 |
| <code>pos_count_80</code> | 53.10%（48.05%〜57.97%） | 44.54%（43.35%〜45.85%） | 18 | 99.48% | −8.48 | −10.85〜−5.77 | 5 |
| <code>pos_count_90</code> | 53.72%（49.00%〜58.45%） | 47.38%（46.12%〜48.73%） | 18 | 99.48% | −8.48 | −10.85〜−5.77 | 5 |
| <code>pos_count_95</code> | 53.97%（49.36%〜58.65%） | 48.54%（47.24%〜49.90%） | 18 | 99.48% | −8.48 | −10.85〜−5.77 | 5 |

<!-- ann144-generated:tables:end -->

## 結果の読み方と限界

- **従来条件の改善は区間によって異なります。** 混合音に対し平均 +0.17 pp、中央値 −0.72 ppで、改善は4/10区間でした。今回首位の80%は平均 +1.07 pp、中央値 +1.09 ppで、改善は6/10区間でした。
- **指定率が同じでも残るセル数は大きく変わります。** 80%指定の実保持率は、絶対IGのセル数80.00%、正IGのセル数39.90%、絶対IGの累積20.72%、正IGの累積10.10%でした。平均改善幅は順に +1.07、−7.37、−6.51、−4.16 ppです。正IGの10条件と累積指定の10条件はいずれも混合音より平均擬似参照CERが高く、平均改善した5条件はすべて絶対IGのセル数指定でした。セル保持量が異なるため、この差から符号だけの効果は切り出せません。
- **80%条件は原音と追加雑音をともに多く残しました。** 60%から80%に上げると、原音のSTFT電力保持率は94.23%から97.79%、追加雑音は74.91%から90.12%になりました。正IG・累積80%では原音42.77%、追加雑音14.88%でした。80%条件の小さな擬似参照CER改善は、雑音だけを多く落とした結果とは解釈できません。
- **IG品質合格の5区間では順位が変わります。** セル数90%が1位（+0.68 pp）、主比較首位の80%は3位（+0.30 pp）、従来の60%は5位（−1.65 pp、改善1/5）でした。主比較には、積分の品質基準を満たさなかった5区間の最後の有効IGも含めています。

20条件を一つの録音内の10区間で探索したため、95%区間は区間間のばらつきを表す記述値です。首位選択後の優越性や他の会話への一般化は保証しません。KotobaとIG生成に使うWhisperは同系統で、採点には参照側の誤りや反復、話者の重なり・背景音・30秒の区間境界も影響します。原音を直接Reazonで認識した場合でも不一致率は68.69%でした。次の検証案は、別録音を加え、人手確認済み参照で条件を事前に固定して比較することです。
