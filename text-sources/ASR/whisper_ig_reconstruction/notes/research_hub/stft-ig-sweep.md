# 強い白色雑音の中で、どのSTFTセルを残すと文字誤りが減るか

白色雑音 −5 dBの共通10発話では、**絶対IGで上位60%のセルを選ぶ `abs_count_60` が20条件中1位**でした。全有効セルの平均 **60.00%** を残すと、別の音声認識モデルReazonの平均CERは **68.21% → 60.77%** に下がり、平均 **+7.44ポイント**（95%区間 −0.35〜+15.17 pp）、**7/10発話で改善**しました。この首位は従来条件そのもので、従来条件との差は **0.00 pp** でした。

**実験完了 2026-12-14 ／ 保存結果の照合 2026-12-15** · 10発話 × 20条件 · 波形検算と採点 200/200件 · IG品質合格 8/10発話

## どのセルを残したか

<figure class="sweep-figure">
<ol class="sweep-steps">
<li><strong>同じ混合音を入力</strong>16 kHzの音声に白色雑音を加えた既存波形。SNRは −5 dB。</li>
<li><strong>Whisper large-v3で符号付きIG</strong>混合音の認識文を固定。振幅ゼロから元のSTFT振幅まで、混合位相を固定して積分。</li>
<li><strong>上位セルを選択</strong>絶対IGまたは正IGで順位を付け、累積寄与率または候補セル数の割合で選ぶ。</li>
<li><strong>保存波形をReazonで採点</strong>選んだセルだけを混合位相のまま逆STFT。Reazonの認識文と正解文を比べてCERを測る。</li>
</ol>
<figcaption>図1．1セルは周波数ビン1個×時間フレーム1個で、各発話の1枚のIGを指定率5種×符号2種×選択法2種の20条件で共有した。</figcaption>
</figure>

Whisper large-v3はIGを**生成**し、Reazon CTCは再構成音を**評価**します。IGの対象スコアは、Whisperが混合音から認識した本文トークンの平均対数確率です。STFTはFFT長400、周期Hann窓400サンプル、ホップ160サンプル、片側201ビン（中心合わせ・反射パディング）。フレーム中心が音声長未満のセルを有効とし、範囲外フレームのマスクは1のままにしました。

| 符号の扱い | 候補と重み | 累積寄与率指定の分母 | セル数指定の分母 |
| --- | --- | --- | --- |
| 絶対IG（abs） | 全有効セル、重みはIGの絶対値 | 全有効セルの絶対IG総和 | 全有効セル数 |
| 正IG（pos） | IGが正のセル、重みはIGの値 | 正IGの総和 | 正のセル数 |

累積指定では上位から足して指定率に達する最小のセル数を、セル数指定では候補数に指定率を掛けて切り捨てた個数を選びます。**説明用の例**として、有効100セルのうち正が40セルなら、セル数60%指定で絶対IGは60個、正IGは24個を残し、全有効セルに対する実保持率はそれぞれ60%、24%です。

## 指定率と実保持率から結果を見る

CERは日本語正規化後の `(置換数 + 削除数 + 挿入数) / 正解文字数` です。発話ごとの改善幅（pp）は `100 × (混合音CER − 再構成音CER)` で、正の値が改善です。

$$
\mathrm{CER}=\frac{S+D+I}{N_{\mathrm{ref}}}, \qquad \Delta\mathrm{CER}_{\mathrm{pp}}=100(\mathrm{CER}_{\mathrm{mix}}-\mathrm{CER}_{\mathrm{recon}})
$$

平均は発話を等しく重み付けし、95%区間は発話を単位にペアを保って再標本化した20,000回の百分位区間（seed 42）です。

<figure class="sweep-figure" aria-label="図2 指定率と平均CER改善幅。数値は20条件の一覧を参照">
<p class="sweep-key"><strong>平均CER改善幅（pp）</strong> · 共通10発話 · 線端は95%区間<br><span class="sweep-abs">● 絶対IG</span>　<span class="sweep-pos">◆ 正IG</span>　破線は改善ゼロ</p>
<div class="sweep-panels">
<div><h3>累積寄与率</h3>
<div class="sweep-chart" aria-hidden="true">
<span class="sweep-y" style="--y:0.0000%"><span>20</span></span>
<span class="sweep-y" style="--y:15.3846%"><span>10</span></span>
<span class="sweep-y zero" style="--y:30.7692%"><span>0</span></span>
<span class="sweep-y" style="--y:46.1538%"><span>-10</span></span>
<span class="sweep-y" style="--y:61.5385%"><span>-20</span></span>
<span class="sweep-y" style="--y:76.9231%"><span>-30</span></span>
<span class="sweep-y" style="--y:92.3077%"><span>-40</span></span>
<span class="sweep-x" style="--x:8%">60</span>
<span class="sweep-x" style="--x:31%">70</span>
<span class="sweep-x" style="--x:54%">80</span>
<span class="sweep-x" style="--x:77%">90</span>
<span class="sweep-x" style="--x:92%">95</span>
<span class="sweep-ci sweep-abs" style="--x:6.5%;--top:23.9978%;--height:47.3812%"></span>
<span class="sweep-abs sweep-point" style="--x:6.5000%;--y:45.4834%" title="abs_mass_60"></span>
<span class="sweep-line sweep-abs" style="clip-path:polygon(6.5% 45.20336230258427%,29.5% 48.901345605830734%,29.5% 49.461345605830736%,6.5% 45.76336230258427%)"></span>
<span class="sweep-ci sweep-abs" style="--x:29.5%;--top:28.3264%;--height:41.1847%"></span>
<span class="sweep-abs sweep-point" style="--x:29.5000%;--y:49.1813%" title="abs_mass_70"></span>
<span class="sweep-line sweep-abs" style="clip-path:polygon(29.5% 48.901345605830734%,52.5% 38.214911521227314%,52.5% 38.77491152122732%,29.5% 49.461345605830736%)"></span>
<span class="sweep-ci sweep-abs" style="--x:52.5%;--top:29.0919%;--height:19.4655%"></span>
<span class="sweep-abs sweep-point" style="--x:52.5000%;--y:38.4949%" title="abs_mass_80"></span>
<span class="sweep-line sweep-abs" style="clip-path:polygon(52.5% 38.214911521227314%,75.5% 31.782261410087493%,75.5% 32.342261410087495%,52.5% 38.77491152122732%)"></span>
<span class="sweep-ci sweep-abs" style="--x:75.5%;--top:16.8177%;--height:30.7767%"></span>
<span class="sweep-abs sweep-point" style="--x:75.5000%;--y:32.0623%" title="abs_mass_90"></span>
<span class="sweep-line sweep-abs" style="clip-path:polygon(75.5% 31.782261410087493%,90.5% 24.201439613018557%,90.5% 24.76143961301856%,75.5% 32.342261410087495%)"></span>
<span class="sweep-ci sweep-abs" style="--x:90.5%;--top:13.6224%;--height:20.9428%"></span>
<span class="sweep-abs sweep-point" style="--x:90.5000%;--y:24.4814%" title="abs_mass_95"></span>
<span class="sweep-ci sweep-pos" style="--x:9.5%;--top:31.0529%;--height:51.1232%"></span>
<span class="sweep-pos sweep-point diamond" style="--x:9.5000%;--y:55.0201%" title="pos_mass_60"></span>
<span class="sweep-line sweep-pos" style="clip-path:polygon(9.5% 54.74007209673113%,32.5% 53.75030099826438%,32.5% 54.31030099826438%,9.5% 55.300072096731135%)"></span>
<span class="sweep-ci sweep-pos" style="--x:32.5%;--top:32.5795%;--height:48.6788%"></span>
<span class="sweep-pos sweep-point diamond" style="--x:32.5000%;--y:54.0303%" title="pos_mass_70"></span>
<span class="sweep-line sweep-pos" style="clip-path:polygon(32.5% 53.75030099826438%,55.5% 55.700200831459405%,55.5% 56.26020083145941%,32.5% 54.31030099826438%)"></span>
<span class="sweep-ci sweep-pos" style="--x:55.5%;--top:33.4772%;--height:50.2556%"></span>
<span class="sweep-pos sweep-point diamond" style="--x:55.5000%;--y:55.9802%" title="pos_mass_80"></span>
<span class="sweep-line sweep-pos" style="clip-path:polygon(55.5% 55.700200831459405%,78.5% 55.12541330015014%,78.5% 55.685413300150145%,55.5% 56.26020083145941%)"></span>
<span class="sweep-ci sweep-pos" style="--x:78.5%;--top:36.1143%;--height:42.6839%"></span>
<span class="sweep-pos sweep-point diamond" style="--x:78.5000%;--y:55.4054%" title="pos_mass_90"></span>
<span class="sweep-line sweep-pos" style="clip-path:polygon(78.5% 55.12541330015014%,93.5% 64.31079313770388%,93.5% 64.87079313770388%,78.5% 55.685413300150145%)"></span>
<span class="sweep-ci sweep-pos" style="--x:93.5%;--top:43.6229%;--height:46.5780%"></span>
<span class="sweep-pos sweep-point diamond" style="--x:93.5000%;--y:64.5908%" title="pos_mass_95"></span>
</div><p class="sweep-axis">指定率（%）</p></div>
<div><h3>候補セル数の割合</h3>
<div class="sweep-chart" aria-hidden="true">
<span class="sweep-y" style="--y:0.0000%"><span>20</span></span>
<span class="sweep-y" style="--y:15.3846%"><span>10</span></span>
<span class="sweep-y zero" style="--y:30.7692%"><span>0</span></span>
<span class="sweep-y" style="--y:46.1538%"><span>-10</span></span>
<span class="sweep-y" style="--y:61.5385%"><span>-20</span></span>
<span class="sweep-y" style="--y:76.9231%"><span>-30</span></span>
<span class="sweep-y" style="--y:92.3077%"><span>-40</span></span>
<span class="sweep-x" style="--x:8%">60</span>
<span class="sweep-x" style="--x:31%">70</span>
<span class="sweep-x" style="--x:54%">80</span>
<span class="sweep-x" style="--x:77%">90</span>
<span class="sweep-x" style="--x:92%">95</span>
<span class="sweep-ci sweep-abs" style="--x:6.5%;--top:7.4271%;--height:23.8755%"></span>
<span class="sweep-abs sweep-point best" style="--x:6.5000%;--y:19.3191%" title="abs_count_60"></span>
<span class="sweep-label sweep-abs" style="--x:6.5%;--y:19.319112110874123%;--dx:8px;--dy:-18px">首位・従来</span>
<span class="sweep-line sweep-abs" style="clip-path:polygon(6.5% 19.03911211087412%,29.5% 21.809730127487562%,29.5% 22.369730127487564%,6.5% 19.599112110874124%)"></span>
<span class="sweep-ci sweep-abs" style="--x:29.5%;--top:12.3689%;--height:19.9440%"></span>
<span class="sweep-abs sweep-point" style="--x:29.5000%;--y:22.0897%" title="abs_count_70"></span>
<span class="sweep-line sweep-abs" style="clip-path:polygon(29.5% 21.809730127487562%,52.5% 22.75335172328307%,52.5% 23.313351723283073%,29.5% 22.369730127487564%)"></span>
<span class="sweep-ci sweep-abs" style="--x:52.5%;--top:16.9409%;--height:13.3562%"></span>
<span class="sweep-abs sweep-point" style="--x:52.5000%;--y:23.0334%" title="abs_count_80"></span>
<span class="sweep-line sweep-abs" style="clip-path:polygon(52.5% 22.75335172328307%,75.5% 28.978241758241754%,75.5% 29.538241758241757%,52.5% 23.313351723283073%)"></span>
<span class="sweep-ci sweep-abs" style="--x:75.5%;--top:24.3999%;--height:9.7166%"></span>
<span class="sweep-abs sweep-point" style="--x:75.5000%;--y:29.2582%" title="abs_count_90"></span>
<span class="sweep-line sweep-abs" style="clip-path:polygon(75.5% 28.978241758241754%,90.5% 29.390329670329667%,90.5% 29.95032967032967%,75.5% 29.538241758241757%)"></span>
<span class="sweep-ci sweep-abs" style="--x:90.5%;--top:26.6178%;--height:5.8608%"></span>
<span class="sweep-abs sweep-point" style="--x:90.5000%;--y:29.6703%" title="abs_count_95"></span>
<span class="sweep-ci sweep-pos" style="--x:9.5%;--top:50.4985%;--height:43.7051%"></span>
<span class="sweep-pos sweep-point diamond" style="--x:9.5000%;--y:70.0395%" title="pos_count_60"></span>
<span class="sweep-line sweep-pos" style="clip-path:polygon(9.5% 69.75951108642184%,32.5% 69.07350118988563%,32.5% 69.63350118988564%,9.5% 70.31951108642184%)"></span>
<span class="sweep-ci sweep-pos" style="--x:32.5%;--top:47.3211%;--height:47.8881%"></span>
<span class="sweep-pos sweep-point diamond" style="--x:32.5000%;--y:69.3535%" title="pos_count_70"></span>
<span class="sweep-line sweep-pos" style="clip-path:polygon(32.5% 69.07350118988563%,55.5% 67.47093708732153%,55.5% 68.03093708732153%,32.5% 69.63350118988564%)"></span>
<span class="sweep-ci sweep-pos" style="--x:55.5%;--top:51.2413%;--height:34.8950%"></span>
<span class="sweep-pos sweep-point diamond" style="--x:55.5000%;--y:67.7509%" title="pos_count_80"></span>
<span class="sweep-line sweep-pos" style="clip-path:polygon(55.5% 67.47093708732153%,78.5% 68.47745980437055%,78.5% 69.03745980437056%,55.5% 68.03093708732153%)"></span>
<span class="sweep-ci sweep-pos" style="--x:78.5%;--top:50.9825%;--height:39.8777%"></span>
<span class="sweep-pos sweep-point diamond" style="--x:78.5000%;--y:68.7575%" title="pos_count_90"></span>
<span class="sweep-line sweep-pos" style="clip-path:polygon(78.5% 68.47745980437055%,93.5% 69.438998265909%,93.5% 69.99899826590901%,78.5% 69.03745980437056%)"></span>
<span class="sweep-ci sweep-pos" style="--x:93.5%;--top:52.5304%;--height:38.8390%"></span>
<span class="sweep-pos sweep-point diamond" style="--x:93.5000%;--y:69.7190%" title="pos_count_95"></span>
</div><p class="sweep-axis">指定率（%）</p></div>
</div>
<figcaption>図2．全10発話で、累積寄与率の最高は絶対IGの95%（+4.09 pp）、候補セル数の割合の最高は従来条件の絶対IG・60%（+7.44 pp）だった。</figcaption></figure>

<figure class="sweep-figure" aria-label="図3 実保持率と平均CER改善幅。数値は20条件の一覧を参照">
<p class="sweep-key"><strong>平均CER改善幅（pp）</strong> · 共通10発話<br><span class="sweep-abs">青＝絶対IG</span>　<span class="sweep-pos">茶＝正IG</span>　● 累積　◆ セル数　数字＝指定率（%）</p>
<div class="sweep-chart scatter" aria-hidden="true">
<span class="sweep-y" style="--y:4.7619%"><span>10</span></span>
<span class="sweep-y zero" style="--y:28.5714%"><span>0</span></span>
<span class="sweep-y" style="--y:52.3810%"><span>-10</span></span>
<span class="sweep-y" style="--y:76.1905%"><span>-20</span></span>
<span class="sweep-y" style="--y:100.0000%"><span>-30</span></span>
<span class="sweep-x" style="--x:0%">0</span>
<span class="sweep-x" style="--x:20%">20</span>
<span class="sweep-x" style="--x:40%">40</span>
<span class="sweep-x" style="--x:60%">60</span>
<span class="sweep-x" style="--x:80%">80</span>
<span class="sweep-x" style="--x:100%">100</span>
<span class="sweep-abs sweep-point" style="--x:8.1557%;--y:51.3433%" title="abs_mass_60"></span>
<span class="sweep-label sweep-abs" style="--x:8.1557%;--y:51.3433%;--dx:-5px;--dy:-16px">60</span>
<span class="sweep-abs sweep-point" style="--x:13.2846%;--y:57.0664%" title="abs_mass_70"></span>
<span class="sweep-label sweep-abs" style="--x:13.2846%;--y:57.0664%;--dx:6px;--dy:0px">70</span>
<span class="sweep-abs sweep-point" style="--x:21.5907%;--y:40.5278%" title="abs_mass_80"></span>
<span class="sweep-label sweep-abs" style="--x:21.5907%;--y:40.5278%;--dx:4px;--dy:-15px">80</span>
<span class="sweep-abs sweep-point" style="--x:36.5309%;--y:30.5725%" title="abs_mass_90"></span>
<span class="sweep-label sweep-abs" style="--x:36.5309%;--y:30.5725%;--dx:4px;--dy:-15px">90</span>
<span class="sweep-abs sweep-point" style="--x:50.3226%;--y:18.8403%" title="abs_mass_95"></span>
<span class="sweep-label sweep-abs" style="--x:50.3226%;--y:18.8403%;--dx:4px;--dy:-15px">95</span>
<span class="sweep-abs sweep-point diamond best" style="--x:59.9994%;--y:10.8510%" title="abs_count_60"></span>
<span class="sweep-label sweep-abs" style="--x:59.9994%;--y:10.8510%;--dx:-9px;--dy:-19px">60</span>
<span class="sweep-abs sweep-point diamond" style="--x:69.9991%;--y:15.1389%" title="abs_count_70"></span>
<span class="sweep-label sweep-abs" style="--x:69.9991%;--y:15.1389%;--dx:4px;--dy:-15px">70</span>
<span class="sweep-abs sweep-point diamond" style="--x:79.9994%;--y:16.5992%" title="abs_count_80"></span>
<span class="sweep-label sweep-abs" style="--x:79.9994%;--y:16.5992%;--dx:4px;--dy:-15px">80</span>
<span class="sweep-abs sweep-point diamond" style="--x:89.9994%;--y:26.2330%" title="abs_count_90"></span>
<span class="sweep-label sweep-abs" style="--x:89.9994%;--y:26.2330%;--dx:-11px;--dy:-16px">90</span>
<span class="sweep-abs sweep-point diamond" style="--x:94.9994%;--y:26.8707%" title="abs_count_95"></span>
<span class="sweep-label sweep-abs" style="--x:94.9994%;--y:26.8707%;--dx:4px;--dy:4px">95</span>
<span class="sweep-pos sweep-point" style="--x:3.6929%;--y:66.1025%" title="pos_mass_60"></span>
<span class="sweep-label sweep-pos" style="--x:3.6929%;--y:66.1025%;--dx:-5px;--dy:-15px">60</span>
<span class="sweep-pos sweep-point" style="--x:6.1464%;--y:64.5707%" title="pos_mass_70"></span>
<span class="sweep-label sweep-pos" style="--x:6.1464%;--y:64.5707%;--dx:-1px;--dy:7px">70</span>
<span class="sweep-pos sweep-point" style="--x:10.2255%;--y:67.5884%" title="pos_mass_80"></span>
<span class="sweep-label sweep-pos" style="--x:10.2255%;--y:67.5884%;--dx:-3px;--dy:17px">80</span>
<span class="sweep-pos sweep-point" style="--x:17.6989%;--y:66.6989%" title="pos_mass_90"></span>
<span class="sweep-label sweep-pos" style="--x:17.6989%;--y:66.6989%;--dx:-1px;--dy:-16px">90</span>
<span class="sweep-pos sweep-point" style="--x:24.6472%;--y:80.9143%" title="pos_mass_95"></span>
<span class="sweep-label sweep-pos" style="--x:24.6472%;--y:80.9143%;--dx:-4px;--dy:-17px">95</span>
<span class="sweep-pos sweep-point diamond" style="--x:29.7605%;--y:89.3469%" title="pos_count_60"></span>
<span class="sweep-label sweep-pos" style="--x:29.7605%;--y:89.3469%;--dx:-6px;--dy:9px">60</span>
<span class="sweep-pos sweep-point diamond" style="--x:34.7208%;--y:88.2852%" title="pos_count_70"></span>
<span class="sweep-label sweep-pos" style="--x:34.7208%;--y:88.2852%;--dx:-6px;--dy:9px">70</span>
<span class="sweep-pos sweep-point diamond" style="--x:39.6812%;--y:85.8050%" title="pos_count_80"></span>
<span class="sweep-label sweep-pos" style="--x:39.6812%;--y:85.8050%;--dx:-6px;--dy:-16px">80</span>
<span class="sweep-pos sweep-point diamond" style="--x:44.6415%;--y:87.3627%" title="pos_count_90"></span>
<span class="sweep-label sweep-pos" style="--x:44.6415%;--y:87.3627%;--dx:-8px;--dy:10px">90</span>
<span class="sweep-pos sweep-point diamond" style="--x:47.1215%;--y:88.8508%" title="pos_count_95"></span>
<span class="sweep-label sweep-pos" style="--x:47.1215%;--y:88.8508%;--dx:6px;--dy:-7px">95</span>
</div><p class="sweep-axis">実保持率（%）＝保持セル数 ÷ 全有効セル数</p>
<figcaption>図3．セル数60%指定の実保持率は絶対IGで60.00%、正IGで29.76%、平均改善幅はそれぞれ+7.44 pp、−25.53 ppだった。</figcaption></figure>



## 20条件の一覧

主比較は全20条件と混合音を採点できた同じ10発話です。混合音の平均CERは68.21%、全保持の再構成音は68.21%、クリーン音声は5.50%でした。「対従来」は `abs_count_60` からのCER改善幅で、正なら従来条件よりCERが下がっています。

| 主順位 | 条件ID | 平均CER (%) | 対混合音 (pp) | 対混合音 95%区間 (pp) | 対従来 (pp) | 対従来 95%区間 (pp) | 改善／同値／悪化 | 発話数 | 品質合格のみの順位 | 品質合格のみ 対混合音 (pp) | 品質合格 発話数 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `abs_count_60` | 60.77 | +7.44 | −0.35〜+15.17 | 0.00 | 0.00〜0.00 | 7／1／2 | 10 | 2 | +5.99 | 8 |
| 2 | `abs_count_70` | 62.57 | +5.64 | −1.00〜+11.96 | −1.80 | −6.98〜+4.16 | 7／1／2 | 10 | 1 | +6.18 | 8 |
| 3 | `abs_count_80` | 63.19 | +5.03 | +0.31〜+8.99 | −2.41 | −8.62〜+3.14 | 8／1／1 | 10 | 3 | +3.42 | 8 |
| 4 | `abs_mass_95` | 64.13 | +4.09 | −2.47〜+11.15 | −3.36 | −8.61〜+0.84 | 5／2／3 | 10 | 5 | +1.35 | 8 |
| 5 | `abs_count_90` | 67.23 | +0.98 | −2.18〜+4.14 | −6.46 | −15.45〜+2.04 | 3／6／1 | 10 | 4 | +2.10 | 8 |
| 6 | `abs_count_95` | 67.50 | +0.71 | −1.11〜+2.70 | −6.73 | −14.31〜+0.47 | 2／7／1 | 10 | 6 | 0.00 | 8 |
| 7 | `abs_mass_90` | 69.05 | −0.84 | −10.94〜+9.07 | −8.28 | −15.62〜−1.44 | 5／1／4 | 10 | 7 | −3.68 | 8 |
| 8 | `abs_mass_80` | 73.24 | −5.02 | −11.56〜+1.09 | −12.46 | −20.48〜−5.24 | 3／1／6 | 10 | 8 | −5.85 | 8 |
| 9 | `abs_mass_60` | 77.78 | −9.56 | −26.40〜+4.40 | −17.01 | −31.87〜−2.61 | 3／1／6 | 10 | 10 | −13.01 | 8 |
| 10 | `abs_mass_70` | 80.18 | −11.97 | −25.18〜+1.59 | −19.41 | −31.59〜−5.35 | 2／0／8 | 10 | 9 | −11.86 | 8 |
| 11 | `pos_mass_70` | 83.33 | −15.12 | −32.82〜−1.18 | −22.56 | −36.56〜−10.18 | 1／1／8 | 10 | 13 | −15.38 | 8 |
| 12 | `pos_mass_60` | 83.98 | −15.76 | −33.41〜−0.18 | −23.21 | −37.95〜−8.21 | 3／0／7 | 10 | 14 | −17.94 | 8 |
| 13 | `pos_mass_90` | 84.23 | −16.01 | −31.22〜−3.47 | −23.46 | −36.00〜−10.67 | 1／2／7 | 10 | 11 | −15.15 | 8 |
| 14 | `pos_mass_80` | 84.60 | −16.39 | −34.43〜−1.76 | −23.83 | −39.06〜−8.43 | 2／0／8 | 10 | 12 | −15.17 | 8 |
| 15 | `pos_mass_95` | 90.20 | −21.98 | −38.63〜−8.35 | −29.43 | −43.32〜−15.36 | 1／0／9 | 10 | 15 | −20.38 | 8 |
| 16 | `pos_count_80` | 92.25 | −24.04 | −35.99〜−13.31 | −31.48 | −42.13〜−19.53 | 0／0／10 | 10 | 16 | −22.95 | 8 |
| 17 | `pos_count_90` | 92.91 | −24.69 | −39.06〜−13.14 | −32.13 | −43.79〜−19.91 | 0／0／10 | 10 | 17 | −23.77 | 8 |
| 18 | `pos_count_70` | 93.29 | −25.08 | −41.89〜−10.76 | −32.52 | −46.09〜−18.76 | 0／1／9 | 10 | 18 | −24.25 | 8 |
| 19 | `pos_count_95` | 93.53 | −25.32 | −39.39〜−14.14 | −32.76 | −43.91〜−21.46 | 0／0／10 | 10 | 19 | −24.55 | 8 |
| 20 | `pos_count_60` | 93.74 | −25.53 | −41.23〜−12.82 | −32.97 | −45.32〜−20.82 | 0／0／10 | 10 | 20 | −24.81 | 8 |

以下の実保持率は全有効セルを分母とします。実累積寄与率は、条件ごとの候補の重み総和に対する割合です。声と雑音の保持率は、それぞれ混合前のSTFTパワー総和に対する、同じマスク内のパワーの割合です。数値は発話ごとの割合を平均しました。

| 条件ID | IG | 選択法 | 指定率 (%) | 実保持率 (%) | 実累積寄与率 (%) | 声保持率 (%) | 雑音保持率 (%) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `abs_count_60` | 絶対 | セル数 | 60 | 60.00 | 97.15 | 97.47 | 75.85 |
| `abs_count_70` | 絶対 | セル数 | 70 | 70.00 | 98.60 | 98.36 | 83.79 |
| `abs_count_80` | 絶対 | セル数 | 80 | 80.00 | 99.46 | 99.04 | 90.51 |
| `abs_mass_95` | 絶対 | 累積 | 95 | 50.32 | 95.00 | 96.27 | 66.91 |
| `abs_count_90` | 絶対 | セル数 | 90 | 90.00 | 99.89 | 99.55 | 96.03 |
| `abs_count_95` | 絶対 | セル数 | 95 | 95.00 | 99.97 | 99.77 | 98.25 |
| `abs_mass_90` | 絶対 | 累積 | 90 | 36.53 | 90.00 | 94.06 | 52.33 |
| `abs_mass_80` | 絶対 | 累積 | 80 | 21.59 | 80.00 | 88.87 | 33.59 |
| `abs_mass_60` | 絶対 | 累積 | 60 | 8.16 | 60.00 | 76.09 | 13.77 |
| `abs_mass_70` | 絶対 | 累積 | 70 | 13.28 | 70.00 | 83.19 | 21.68 |
| `pos_mass_70` | 正 | 累積 | 70 | 6.15 | 70.00 | 47.18 | 9.73 |
| `pos_mass_60` | 正 | 累積 | 60 | 3.69 | 60.00 | 43.17 | 5.97 |
| `pos_mass_90` | 正 | 累積 | 90 | 17.70 | 90.00 | 53.38 | 25.02 |
| `pos_mass_80` | 正 | 累積 | 80 | 10.23 | 80.00 | 50.47 | 15.58 |
| `pos_mass_95` | 正 | 累積 | 95 | 24.65 | 95.00 | 54.47 | 32.40 |
| `pos_count_80` | 正 | セル数 | 80 | 39.68 | 99.48 | 55.94 | 44.32 |
| `pos_count_90` | 正 | セル数 | 90 | 44.64 | 99.89 | 56.18 | 47.05 |
| `pos_count_70` | 正 | セル数 | 70 | 34.72 | 98.64 | 55.57 | 41.01 |
| `pos_count_95` | 正 | セル数 | 95 | 47.12 | 99.98 | 56.31 | 48.15 |
| `pos_count_60` | 正 | セル数 | 60 | 29.76 | 97.24 | 55.09 | 37.10 |

## IG品質と欠測

Gauss–Legendre積分を128点から開始し、未達の場合は256、512、1024点で再計算しました。IG総和とスコア差の残差は、絶対値が0.01以下、またはスコア差の絶対値が10⁻⁶以上で相対残差が10%以下なら合格です。合格した8発話と、1024点でも品質未達だった2発話を区別しました。未達の2発話は有限かつ非ゼロの最後のIGを使い、主比較に含めています。

| 確認項目 | 結果 |
| --- | --- |
| 入力・全保持波形の検算 | 10/10発話通過 |
| IG品質合格 | 8発話（128点で3、256点で1、512点で3、1024点で1） |
| IG品質未達 | 2発話（1024点の結果を採用） |
| 再構成条件の波形検査・CER採点 | 200/200件有効 |
| 対照のCER採点 | 30/30件有効 |
| 欠測・条件未定義・波形検算失敗・採点失敗 | 各0件 |

品質合格発話のみの全条件順位は一覧表の「品質合格のみの順位」で確認できます。8発話では **絶対IG・セル数70%が1位（平均CER 61.18%、混合音比 +6.18 pp）**、絶対IG・セル数60%は2位（61.37%、+5.99 pp）でした。70%と60%の差は **+0.19 pp**（95%区間 −5.39〜+6.53 pp）です。条件ごとの全有効例も各10発話で、主比較と一致しました。

## 今回の結果から言えること

- **最良条件と従来条件。** 今回の10発話で最も平均CERが低かったのは従来の絶対IG・セル数60%でした。混合音から7発話で改善、1発話で同値、2発話で悪化し、改善幅の中央値は+8.04 ppでした。次点の70%に対する平均差は1.80 ppで、発話ごとに優劣が入れ替わりました。
- **指定率と保持量。** 指定60%でも実保持率は絶対IGで8.16%（累積）と60.00%（セル数）、正IGで3.69%（累積）と29.76%（セル数）でした。絶対IGの累積95%と正IGのセル数95%は実保持率が比較的近く（50.32%と47.12%）、改善幅は+4.09 ppと−25.32 ppでした。符号の比較には保持量の違いも含まれ、どのセルを残すかと残す量の効果をこの探索だけで切り分けることはできません。
- **残った声と雑音。** 首位条件は声のパワー97.47%、雑音75.85%を保持しました。正IG・セル数60%では雑音37.10%まで低下する一方、声も55.09%まで低下し、CERは平均25.53 pp悪化しました。全10発話では平均改善が正の条件は20中6条件で、すべて絶対IGでした。
- **探索結果の範囲。** 同じ10発話を20条件の選定と評価に使いました。95%区間は選定前に定めた各条件の記述用で、首位選定後の優越性を保証しません。品質合格例のみでの順位の入れ替わりも踏まえ、次の検証案は、条件を先に固定し、今回未使用の発話で60%と70%を比較することです。

[実験結果一覧に戻る](../../../../../ASR/whisper_ig_reconstruction/notes/research_hub/results.html)
