# 高寄与領域に残った雑音と、選択で失った声を分けて測る

2026-12-10 実験完了 ｜ 10発話 × 4生成モデル × 2方式 ｜ 主評価 Reazon CTC

Whisper large-v3の**残留雑音を理想的に除いたときのCER差（A→B）**は、Reazonでabs95が **+6.12 pp**、pos95が **+18.63 pp**、**選択で落とした声を戻したときのCER差（B→C）**は **−0.27 pp**、**+15.22 pp**でした（各10/10発話）。Whisperのabs95→pos95で残留雑音のパワー率は **84.62→38.20%**、失った声のパワー率は **2.27→44.77%** でした。ReazonのB→Cの平均は、pos95では4モデルともCERが低下し（+1.18〜+15.22 pp）、abs95ではCSJ Transformerが0.00 pp、残る3モデルが−0.37〜−0.27 ppでした（全群10/10発話）。

<nav class="oracle-jumps" aria-label="ページ内の見出し"><a href="#method">仕組み</a><a href="#cer">認識結果</a><a href="#acoustics">音響結果</a><a href="#tables">CER詳細表</a><a href="#conclusion">結論</a></nav>



<h2 id="method">同じマスクで雑音と声を切り分ける</h2>

<figure class="oracle-figure">
  <div class="oracle-flow">
    <div class="oracle-flow-box"><strong>混合音 mixture</strong>混合前の声 ＋ 加えた雑音</div>
    <div class="oracle-arrow" aria-hidden="true">↓</div>
    <div class="oracle-flow-box"><strong>各生成モデルの符号付きIntegrated Gradients（IG）</strong>そのモデル自身が混合音から認識した文を固定し、文の平均対数確率に対するSTFT振幅セルの寄与を計算</div>
    <div class="oracle-arrow" aria-hidden="true">↓ 寄与の大きいセルから保持</div>
    <div class="oracle-split">
      <div class="oracle-flow-box"><strong>abs95</strong>IGの絶対値を足し、絶対値総和の95%に達するまで保持</div>
      <div class="oracle-flow-box"><strong>pos95</strong>正のIGを足し、正の値の総和の95%に達するまで保持</div>
    </div>
    <div class="oracle-arrow" aria-hidden="true">↓ 同じ方式・発話のマスクを適用</div>
    <div class="oracle-split oracle-split-three">
      <div class="oracle-flow-box"><strong>A ｜ 選択後の混合音</strong>混合音にマスク</div>
      <div class="oracle-flow-box"><strong>B ｜ 選択後の声</strong>混合前の声にAと同じマスク<br><small>混合前の声を使う診断用参照音</small></div>
      <div class="oracle-flow-box"><strong>C ｜ 全域の声</strong>混合前の声の全域を保持</div>
    </div>
    <div class="oracle-arrow" aria-hidden="true">↓ 波形どうしを引く</div>
    <div class="oracle-split">
      <div class="oracle-flow-box oracle-noise"><strong>R = A − B</strong>選んだ領域に残った雑音</div>
      <div class="oracle-flow-box oracle-speech"><strong>L = C − B</strong>領域の選択で落とした声</div>
    </div>
  </div>
  <figcaption>95%は方式ごとに定めた寄与の総和に対する割合で、保持面積は有効な時間周波数セルの個数で測ります。</figcaption>
</figure>

生成モデルはCSJ Transformer、CSJ Conformer、LaboroTV Conformer、Whisper large-v3の4種です。各モデルで、混合音の位相を固定してSTFT振幅に対するIGを計算しました（ゼロ振幅を基準、Gauss–Legendre 128点）。STFTは16 kHz、周期Hann窓25 ms、ホップ10 msです。面積とパワーの集計は発話範囲内に中心を持つフレームで行います。

<h2 id="cer">図1　雑音を除くと、声を戻すと、CERはどれだけ変わるか</h2>

CERは文字誤り率で、置換・削除・挿入の和を参照文字数で割った値です。横軸は処置前のCERから処置後のCERを引いたポイント差（pp）、縦軸は生成モデルとマスク方式です。2面で同じ発話を比較し、ゼロ線より右はCER低下、左はCER上昇を表します。

<figure class="oracle-figure" aria-label="ReazonのCER対応差の分布と群平均">



<div class="oracle-figure oracle-public">
<p class="oracle-chart-key">数字・棒＝10 pp幅ごとの発話数（0ちょうどは独立に集計）、◇＝群平均。</p>
<div class="oracle-panels">
<section class="oracle-panel oracle-noise"><h3>A→B　残った雑音を理想的に除く</h3>
<p class="oracle-grid-label">横軸 CER(A) − CER(B)（pp）<br>縦軸 生成モデル・方式・発話数</p>
<div class="oracle-plot-axis" aria-hidden="true"><span></span><div class="oracle-scale"><span style="--x:0.000000%">−10</span><span style="--x:12.500000%" class="oracle-zero-label">0</span><span style="--x:25.000000%">10</span><span style="--x:50.000000%">30</span><span style="--x:75.000000%">50</span><span style="--x:100.000000%">70</span></div></div>
<div class="oracle-plot-row"><span class="oracle-group"><strong>CSJ Transformer</strong><small>abs95 · n=10</small></span><div class="oracle-track" role="img" aria-label="平均 +8.17 pp。0ちょうど ppに1件、0超〜10未満 ppに6件、10以上20未満 ppに3件"><span class="oracle-mark oracle-bin" style="--x:12.500000%;--count:2.5px" title="0ちょうど pp：1発話">1<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:18.750000%;--count:15.0px" title="0超〜10未満 pp：6発話">6<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:31.250000%;--count:7.5px" title="10以上20未満 pp：3発話">3<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-mean" style="--x:22.717969%" title="平均 +8.17 pp"></span></div></div>
<div class="oracle-plot-row"><span class="oracle-group"><strong>CSJ Transformer</strong><small>pos95 · n=10</small></span><div class="oracle-track" role="img" aria-label="平均 +16.31 pp。0ちょうど ppに1件、0超〜10未満 ppに3件、10以上20未満 ppに2件、20以上30未満 ppに3件、40以上50未満 ppに1件"><span class="oracle-mark oracle-bin" style="--x:12.500000%;--count:2.5px" title="0ちょうど pp：1発話">1<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:18.750000%;--count:7.5px" title="0超〜10未満 pp：3発話">3<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:31.250000%;--count:5.0px" title="10以上20未満 pp：2発話">2<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:43.750000%;--count:7.5px" title="20以上30未満 pp：3発話">3<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:68.750000%;--count:2.5px" title="40以上50未満 pp：1発話">1<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-mean" style="--x:32.881692%" title="平均 +16.31 pp"></span></div></div>
<div class="oracle-plot-row"><span class="oracle-group"><strong>CSJ Conformer</strong><small>abs95 · n=10</small></span><div class="oracle-track" role="img" aria-label="平均 +6.83 pp。0ちょうど ppに2件、0超〜10未満 ppに5件、10以上20未満 ppに3件"><span class="oracle-mark oracle-bin" style="--x:12.500000%;--count:5.0px" title="0ちょうど pp：2発話">2<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:18.750000%;--count:12.5px" title="0超〜10未満 pp：5発話">5<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:31.250000%;--count:7.5px" title="10以上20未満 pp：3発話">3<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-mean" style="--x:21.039618%" title="平均 +6.83 pp"></span></div></div>
<div class="oracle-plot-row"><span class="oracle-group"><strong>CSJ Conformer</strong><small>pos95 · n=10</small></span><div class="oracle-track" role="img" aria-label="平均 +16.82 pp。-10以上0未満 ppに1件、0超〜10未満 ppに1件、10以上20未満 ppに5件、20以上30未満 ppに1件、30以上40未満 ppに1件、40以上50未満 ppに1件"><span class="oracle-mark oracle-bin" style="--x:6.250000%;--count:2.5px" title="-10以上0未満 pp：1発話">1<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:18.750000%;--count:2.5px" title="0超〜10未満 pp：1発話">1<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:31.250000%;--count:12.5px" title="10以上20未満 pp：5発話">5<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:43.750000%;--count:2.5px" title="20以上30未満 pp：1発話">1<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:56.250000%;--count:2.5px" title="30以上40未満 pp：1発話">1<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:68.750000%;--count:2.5px" title="40以上50未満 pp：1発話">1<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-mean" style="--x:33.527461%" title="平均 +16.82 pp"></span></div></div>
<div class="oracle-plot-row"><span class="oracle-group"><strong>LaboroTV Conformer</strong><small>abs95 · n=10</small></span><div class="oracle-track" role="img" aria-label="平均 +6.17 pp。0ちょうど ppに1件、0超〜10未満 ppに8件、10以上20未満 ppに1件"><span class="oracle-mark oracle-bin" style="--x:12.500000%;--count:2.5px" title="0ちょうど pp：1発話">1<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:18.750000%;--count:20.0px" title="0超〜10未満 pp：8発話">8<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:31.250000%;--count:2.5px" title="10以上20未満 pp：1発話">1<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-mean" style="--x:20.212412%" title="平均 +6.17 pp"></span></div></div>
<div class="oracle-plot-row"><span class="oracle-group"><strong>LaboroTV Conformer</strong><small>pos95 · n=10</small></span><div class="oracle-track" role="img" aria-label="平均 +8.64 pp。-10以上0未満 ppに1件、0ちょうど ppに3件、0超〜10未満 ppに1件、10以上20未満 ppに4件、20以上30未満 ppに1件"><span class="oracle-mark oracle-bin" style="--x:6.250000%;--count:2.5px" title="-10以上0未満 pp：1発話">1<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:12.500000%;--count:7.5px" title="0ちょうど pp：3発話">3<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:18.750000%;--count:2.5px" title="0超〜10未満 pp：1発話">1<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:31.250000%;--count:10.0px" title="10以上20未満 pp：4発話">4<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:43.750000%;--count:2.5px" title="20以上30未満 pp：1発話">1<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-mean" style="--x:23.299231%" title="平均 +8.64 pp"></span></div></div>
<div class="oracle-plot-row"><span class="oracle-group"><strong>Whisper large-v3</strong><small>abs95 · n=10</small></span><div class="oracle-track" role="img" aria-label="平均 +6.12 pp。0ちょうど ppに4件、0超〜10未満 ppに3件、10以上20未満 ppに3件"><span class="oracle-mark oracle-bin" style="--x:12.500000%;--count:10.0px" title="0ちょうど pp：4発話">4<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:18.750000%;--count:7.5px" title="0超〜10未満 pp：3発話">3<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:31.250000%;--count:7.5px" title="10以上20未満 pp：3発話">3<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-mean" style="--x:20.155680%" title="平均 +6.12 pp"></span></div></div>
<div class="oracle-plot-row"><span class="oracle-group"><strong>Whisper large-v3</strong><small>pos95 · n=10</small></span><div class="oracle-track" role="img" aria-label="平均 +18.63 pp。-10以上0未満 ppに1件、0ちょうど ppに2件、10以上20未満 ppに3件、20以上30未満 ppに1件、30以上40未満 ppに2件、60以上70未満 ppに1件"><span class="oracle-mark oracle-bin" style="--x:6.250000%;--count:2.5px" title="-10以上0未満 pp：1発話">1<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:12.500000%;--count:5.0px" title="0ちょうど pp：2発話">2<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:31.250000%;--count:7.5px" title="10以上20未満 pp：3発話">3<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:43.750000%;--count:2.5px" title="20以上30未満 pp：1発話">1<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:56.250000%;--count:5.0px" title="30以上40未満 pp：2発話">2<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:93.750000%;--count:2.5px" title="60以上70未満 pp：1発話">1<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-mean" style="--x:35.785735%" title="平均 +18.63 pp"></span></div></div>
<div class="oracle-direction"><span>← CER上昇</span><span>0は同値</span><span>CER低下 →</span></div></section>
<section class="oracle-panel oracle-speech"><h3>B→C　選択で落とした声を戻す</h3>
<p class="oracle-grid-label">横軸 CER(B) − CER(C)（pp）<br>縦軸 生成モデル・方式・発話数</p>
<div class="oracle-plot-axis" aria-hidden="true"><span></span><div class="oracle-scale"><span style="--x:0.000000%">−10</span><span style="--x:12.500000%" class="oracle-zero-label">0</span><span style="--x:25.000000%">10</span><span style="--x:50.000000%">30</span><span style="--x:75.000000%">50</span><span style="--x:100.000000%">70</span></div></div>
<div class="oracle-plot-row"><span class="oracle-group"><strong>CSJ Transformer</strong><small>abs95 · n=10</small></span><div class="oracle-track" role="img" aria-label="平均 0.00 pp。0ちょうど ppに10件"><span class="oracle-mark oracle-bin" style="--x:12.500000%;--count:25.0px" title="0ちょうど pp：10発話">10<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-mean" style="--x:12.500000%" title="平均 0.00 pp"></span></div></div>
<div class="oracle-plot-row"><span class="oracle-group"><strong>CSJ Transformer</strong><small>pos95 · n=10</small></span><div class="oracle-track" role="img" aria-label="平均 +6.17 pp。0ちょうど ppに3件、0超〜10未満 ppに4件、10以上20未満 ppに3件"><span class="oracle-mark oracle-bin" style="--x:12.500000%;--count:7.5px" title="0ちょうど pp：3発話">3<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:18.750000%;--count:10.0px" title="0超〜10未満 pp：4発話">4<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:31.250000%;--count:7.5px" title="10以上20未満 pp：3発話">3<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-mean" style="--x:20.216175%" title="平均 +6.17 pp"></span></div></div>
<div class="oracle-plot-row"><span class="oracle-group"><strong>CSJ Conformer</strong><small>abs95 · n=10</small></span><div class="oracle-track" role="img" aria-label="平均 −0.37 pp。-10以上0未満 ppに1件、0ちょうど ppに9件"><span class="oracle-mark oracle-bin" style="--x:6.250000%;--count:2.5px" title="-10以上0未満 pp：1発話">1<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:12.500000%;--count:22.5px" title="0ちょうど pp：9発話">9<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-mean" style="--x:12.037037%" title="平均 −0.37 pp"></span></div></div>
<div class="oracle-plot-row"><span class="oracle-group"><strong>CSJ Conformer</strong><small>pos95 · n=10</small></span><div class="oracle-track" role="img" aria-label="平均 +3.79 pp。0ちょうど ppに6件、0超〜10未満 ppに2件、10以上20未満 ppに2件"><span class="oracle-mark oracle-bin" style="--x:12.500000%;--count:15.0px" title="0ちょうど pp：6発話">6<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:18.750000%;--count:5.0px" title="0超〜10未満 pp：2発話">2<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:31.250000%;--count:5.0px" title="10以上20未満 pp：2発話">2<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-mean" style="--x:17.241473%" title="平均 +3.79 pp"></span></div></div>
<div class="oracle-plot-row"><span class="oracle-group"><strong>LaboroTV Conformer</strong><small>abs95 · n=10</small></span><div class="oracle-track" role="img" aria-label="平均 −0.37 pp。-10以上0未満 ppに1件、0ちょうど ppに9件"><span class="oracle-mark oracle-bin" style="--x:6.250000%;--count:2.5px" title="-10以上0未満 pp：1発話">1<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:12.500000%;--count:22.5px" title="0ちょうど pp：9発話">9<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-mean" style="--x:12.037037%" title="平均 −0.37 pp"></span></div></div>
<div class="oracle-plot-row"><span class="oracle-group"><strong>LaboroTV Conformer</strong><small>pos95 · n=10</small></span><div class="oracle-track" role="img" aria-label="平均 +1.18 pp。0ちょうど ppに7件、0超〜10未満 ppに3件"><span class="oracle-mark oracle-bin" style="--x:12.500000%;--count:17.5px" title="0ちょうど pp：7発話">7<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:18.750000%;--count:7.5px" title="0超〜10未満 pp：3発話">3<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-mean" style="--x:13.976476%" title="平均 +1.18 pp"></span></div></div>
<div class="oracle-plot-row"><span class="oracle-group"><strong>Whisper large-v3</strong><small>abs95 · n=10</small></span><div class="oracle-track" role="img" aria-label="平均 −0.27 pp。-10以上0未満 ppに1件、0ちょうど ppに9件"><span class="oracle-mark oracle-bin" style="--x:6.250000%;--count:2.5px" title="-10以上0未満 pp：1発話">1<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:12.500000%;--count:22.5px" title="0ちょうど pp：9発話">9<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-mean" style="--x:12.162162%" title="平均 −0.27 pp"></span></div></div>
<div class="oracle-plot-row"><span class="oracle-group"><strong>Whisper large-v3</strong><small>pos95 · n=10</small></span><div class="oracle-track" role="img" aria-label="平均 +15.22 pp。-10以上0未満 ppに1件、0ちょうど ppに1件、0超〜10未満 ppに3件、10以上20未満 ppに3件、20以上30未満 ppに1件、60以上70未満 ppに1件"><span class="oracle-mark oracle-bin" style="--x:6.250000%;--count:2.5px" title="-10以上0未満 pp：1発話">1<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:12.500000%;--count:2.5px" title="0ちょうど pp：1発話">1<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:18.750000%;--count:7.5px" title="0超〜10未満 pp：3発話">3<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:31.250000%;--count:7.5px" title="10以上20未満 pp：3発話">3<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:43.750000%;--count:2.5px" title="20以上30未満 pp：1発話">1<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-bin" style="--x:93.750000%;--count:2.5px" title="60以上70未満 pp：1発話">1<i class="oracle-bin-bar"></i></span><span class="oracle-mark oracle-mean" style="--x:31.521598%" title="平均 +15.22 pp"></span></div></div>
<div class="oracle-direction"><span>← CER上昇</span><span>0は同値</span><span>CER低下 →</span></div></section>
</div></div>

<figcaption>ReazonのA→Bは8群すべてで平均CERが低下し（+6.12〜+18.63 pp）、Whisper large-v3のpos95ではB→Cでも+15.22 pp低下しました（全群n=10）。</figcaption>
</figure>

<h2 id="acoustics">図2　残った雑音と落とした声のパワー</h2>

雑音残留率の分母は**元の雑音全体**のSTFTパワー（各セルの二乗振幅の和）、声損失率の分母は**元の声全体**のSTFTパワーです。保持面積率の分母は有効な時間周波数セルの総数です。発話ごとに各比率を求め、各群10発話を等重みで平均しました。

<figure class="oracle-figure" aria-label="生成モデル・方式別の残留雑音率、声損失率、保持面積率">
<div class="oracle-acoustics" role="table" aria-label="横軸 0〜100%、縦軸 生成モデル・方式">
<div class="oracle-acoustic-row" role="row">
<span class="oracle-acoustic-head" role="columnheader"><strong>生成モデル<br>方式・件数</strong></span>
<span class="oracle-acoustic-head" role="columnheader"><strong>残った雑音</strong><span class="oracle-bar-scale"><span>0</span><span>100%</span></span></span>
<span class="oracle-acoustic-head" role="columnheader"><strong>失った声</strong><span class="oracle-bar-scale"><span>0</span><span>100%</span></span></span>
<span class="oracle-acoustic-head" role="columnheader"><strong>保持面積</strong><span class="oracle-bar-scale"><span>0</span><span>100%</span></span></span>
</div>
<div class="oracle-acoustic-row" role="row"><span class="oracle-acoustic-cell oracle-group" role="rowheader"><strong>CSJ Transformer</strong><small>abs95 · n=10</small></span>
<span class="oracle-acoustic-cell oracle-noise" role="cell"><span class="oracle-bar-label">82.44%</span><span class="oracle-bar-track" aria-hidden="true"><i style="--value:82.435934%"></i></span></span>
<span class="oracle-acoustic-cell oracle-speech" role="cell"><span class="oracle-bar-label">4.88%</span><span class="oracle-bar-track" aria-hidden="true"><i style="--value:4.876837%"></i></span></span>
<span class="oracle-acoustic-cell oracle-area" role="cell"><span class="oracle-bar-label">48.33%</span><span class="oracle-bar-track" aria-hidden="true"><i style="--value:48.332138%"></i></span></span>
</div>
<div class="oracle-acoustic-row" role="row"><span class="oracle-acoustic-cell oracle-group" role="rowheader"><strong>CSJ Transformer</strong><small>pos95 · n=10</small></span>
<span class="oracle-acoustic-cell oracle-noise" role="cell"><span class="oracle-bar-label">41.02%</span><span class="oracle-bar-track" aria-hidden="true"><i style="--value:41.018877%"></i></span></span>
<span class="oracle-acoustic-cell oracle-speech" role="cell"><span class="oracle-bar-label">44.05%</span><span class="oracle-bar-track" aria-hidden="true"><i style="--value:44.053636%"></i></span></span>
<span class="oracle-acoustic-cell oracle-area" role="cell"><span class="oracle-bar-label">23.09%</span><span class="oracle-bar-track" aria-hidden="true"><i style="--value:23.093067%"></i></span></span>
</div>
<div class="oracle-acoustic-row" role="row"><span class="oracle-acoustic-cell oracle-group" role="rowheader"><strong>CSJ Conformer</strong><small>abs95 · n=10</small></span>
<span class="oracle-acoustic-cell oracle-noise" role="cell"><span class="oracle-bar-label">82.21%</span><span class="oracle-bar-track" aria-hidden="true"><i style="--value:82.208025%"></i></span></span>
<span class="oracle-acoustic-cell oracle-speech" role="cell"><span class="oracle-bar-label">4.56%</span><span class="oracle-bar-track" aria-hidden="true"><i style="--value:4.563773%"></i></span></span>
<span class="oracle-acoustic-cell oracle-area" role="cell"><span class="oracle-bar-label">49.55%</span><span class="oracle-bar-track" aria-hidden="true"><i style="--value:49.551827%"></i></span></span>
</div>
<div class="oracle-acoustic-row" role="row"><span class="oracle-acoustic-cell oracle-group" role="rowheader"><strong>CSJ Conformer</strong><small>pos95 · n=10</small></span>
<span class="oracle-acoustic-cell oracle-noise" role="cell"><span class="oracle-bar-label">42.03%</span><span class="oracle-bar-track" aria-hidden="true"><i style="--value:42.032034%"></i></span></span>
<span class="oracle-acoustic-cell oracle-speech" role="cell"><span class="oracle-bar-label">39.75%</span><span class="oracle-bar-track" aria-hidden="true"><i style="--value:39.745719%"></i></span></span>
<span class="oracle-acoustic-cell oracle-area" role="cell"><span class="oracle-bar-label">24.06%</span><span class="oracle-bar-track" aria-hidden="true"><i style="--value:24.061071%"></i></span></span>
</div>
<div class="oracle-acoustic-row" role="row"><span class="oracle-acoustic-cell oracle-group" role="rowheader"><strong>LaboroTV Conformer</strong><small>abs95 · n=10</small></span>
<span class="oracle-acoustic-cell oracle-noise" role="cell"><span class="oracle-bar-label">74.44%</span><span class="oracle-bar-track" aria-hidden="true"><i style="--value:74.441228%"></i></span></span>
<span class="oracle-acoustic-cell oracle-speech" role="cell"><span class="oracle-bar-label">3.94%</span><span class="oracle-bar-track" aria-hidden="true"><i style="--value:3.944327%"></i></span></span>
<span class="oracle-acoustic-cell oracle-area" role="cell"><span class="oracle-bar-label">44.40%</span><span class="oracle-bar-track" aria-hidden="true"><i style="--value:44.401461%"></i></span></span>
</div>
<div class="oracle-acoustic-row" role="row"><span class="oracle-acoustic-cell oracle-group" role="rowheader"><strong>LaboroTV Conformer</strong><small>pos95 · n=10</small></span>
<span class="oracle-acoustic-cell oracle-noise" role="cell"><span class="oracle-bar-label">36.12%</span><span class="oracle-bar-track" aria-hidden="true"><i style="--value:36.124189%"></i></span></span>
<span class="oracle-acoustic-cell oracle-speech" role="cell"><span class="oracle-bar-label">37.96%</span><span class="oracle-bar-track" aria-hidden="true"><i style="--value:37.961816%"></i></span></span>
<span class="oracle-acoustic-cell oracle-area" role="cell"><span class="oracle-bar-label">21.88%</span><span class="oracle-bar-track" aria-hidden="true"><i style="--value:21.881369%"></i></span></span>
</div>
<div class="oracle-acoustic-row" role="row"><span class="oracle-acoustic-cell oracle-group" role="rowheader"><strong>Whisper large-v3</strong><small>abs95 · n=10</small></span>
<span class="oracle-acoustic-cell oracle-noise" role="cell"><span class="oracle-bar-label">84.62%</span><span class="oracle-bar-track" aria-hidden="true"><i style="--value:84.622004%"></i></span></span>
<span class="oracle-acoustic-cell oracle-speech" role="cell"><span class="oracle-bar-label">2.27%</span><span class="oracle-bar-track" aria-hidden="true"><i style="--value:2.269520%"></i></span></span>
<span class="oracle-acoustic-cell oracle-area" role="cell"><span class="oracle-bar-label">36.73%</span><span class="oracle-bar-track" aria-hidden="true"><i style="--value:36.733989%"></i></span></span>
</div>
<div class="oracle-acoustic-row" role="row"><span class="oracle-acoustic-cell oracle-group" role="rowheader"><strong>Whisper large-v3</strong><small>pos95 · n=10</small></span>
<span class="oracle-acoustic-cell oracle-noise" role="cell"><span class="oracle-bar-label">38.20%</span><span class="oracle-bar-track" aria-hidden="true"><i style="--value:38.203773%"></i></span></span>
<span class="oracle-acoustic-cell oracle-speech" role="cell"><span class="oracle-bar-label">44.77%</span><span class="oracle-bar-track" aria-hidden="true"><i style="--value:44.773616%"></i></span></span>
<span class="oracle-acoustic-cell oracle-area" role="cell"><span class="oracle-bar-label">17.77%</span><span class="oracle-bar-track" aria-hidden="true"><i style="--value:17.769034%"></i></span></span>
</div>
</div>
<figcaption>4モデルともabs95→pos95で保持面積が36.73〜49.55%から17.77〜24.06%に縮み、残留雑音は74.44〜84.62%から36.12〜42.03%に減り、声の損失は2.27〜4.88%から37.96〜44.77%に増えました（各群n=10）。</figcaption>
</figure>

<h2 id="tables">CERの全数値と評価の内訳</h2>

各CERは発話ごとの率（%）の平均です。差は同じ発話で **出発側のCER − 到着側のCER** を求めた平均（pp）で、下段の件数は **改善・同値・悪化** の順です。mixture→Aも到着側のCERが下がると正になります（保存集計の A − mixture は符号を反転）。比較には同じ発話を使い、丸めは表示時に行いました。表は横にスクロールできます。

### 主評価 Reazon CTC

<div class="table-scroll oracle-table-wrap" role="region" aria-label="主評価 Reazon CTC" tabindex="0">
<table class="oracle-cer-table"><thead><tr><th scope="col" rowspan="2">生成モデル</th><th scope="col" rowspan="2">方式</th><th scope="col" rowspan="2">有効／予定</th><th scope="colgroup" colspan="4">CER（%）</th><th scope="colgroup" colspan="3">対応差（pp）と件数</th></tr>
<tr><th scope="col">mixture</th><th scope="col">A</th><th scope="col">B</th><th scope="col">C</th><th scope="col">A − B</th><th scope="col">B − C</th><th scope="col">mixture − A</th></tr></thead><tbody>
<tr><th scope="row">CSJ Transformer</th><td>abs95</td><td>10/10</td><td>14.36</td><td>17.32</td><td>9.15</td><td>9.15</td><td class="oracle-cmp"><strong>+8.17</strong><small>9 / 1 / 0</small></td><td class="oracle-cmp"><strong>0.00</strong><small>0 / 10 / 0</small></td><td class="oracle-cmp"><strong>−2.96</strong><small>0 / 4 / 6</small></td></tr>
<tr><th scope="row">CSJ Transformer</th><td>pos95</td><td>10/10</td><td>14.36</td><td>31.62</td><td>15.32</td><td>9.15</td><td class="oracle-cmp"><strong>+16.31</strong><small>9 / 1 / 0</small></td><td class="oracle-cmp"><strong>+6.17</strong><small>7 / 3 / 0</small></td><td class="oracle-cmp"><strong>−17.27</strong><small>0 / 0 / 10</small></td></tr>
<tr><th scope="row">CSJ Conformer</th><td>abs95</td><td>10/10</td><td>14.36</td><td>15.61</td><td>8.78</td><td>9.15</td><td class="oracle-cmp"><strong>+6.83</strong><small>8 / 2 / 0</small></td><td class="oracle-cmp"><strong>−0.37</strong><small>0 / 9 / 1</small></td><td class="oracle-cmp"><strong>−1.25</strong><small>2 / 4 / 4</small></td></tr>
<tr><th scope="row">CSJ Conformer</th><td>pos95</td><td>10/10</td><td>14.36</td><td>29.76</td><td>12.94</td><td>9.15</td><td class="oracle-cmp"><strong>+16.82</strong><small>9 / 0 / 1</small></td><td class="oracle-cmp"><strong>+3.79</strong><small>4 / 6 / 0</small></td><td class="oracle-cmp"><strong>−15.41</strong><small>1 / 0 / 9</small></td></tr>
<tr><th scope="row">LaboroTV Conformer</th><td>abs95</td><td>10/10</td><td>14.36</td><td>14.95</td><td>8.78</td><td>9.15</td><td class="oracle-cmp"><strong>+6.17</strong><small>9 / 1 / 0</small></td><td class="oracle-cmp"><strong>−0.37</strong><small>0 / 9 / 1</small></td><td class="oracle-cmp"><strong>−0.59</strong><small>3 / 3 / 4</small></td></tr>
<tr><th scope="row">LaboroTV Conformer</th><td>pos95</td><td>10/10</td><td>14.36</td><td>18.97</td><td>10.33</td><td>9.15</td><td class="oracle-cmp"><strong>+8.64</strong><small>6 / 3 / 1</small></td><td class="oracle-cmp"><strong>+1.18</strong><small>3 / 7 / 0</small></td><td class="oracle-cmp"><strong>−4.61</strong><small>2 / 4 / 4</small></td></tr>
<tr><th scope="row">Whisper large-v3</th><td>abs95</td><td>10/10</td><td>14.36</td><td>15.00</td><td>8.88</td><td>9.15</td><td class="oracle-cmp"><strong>+6.12</strong><small>6 / 4 / 0</small></td><td class="oracle-cmp"><strong>−0.27</strong><small>0 / 9 / 1</small></td><td class="oracle-cmp"><strong>−0.64</strong><small>2 / 5 / 3</small></td></tr>
<tr><th scope="row">Whisper large-v3</th><td>pos95</td><td>10/10</td><td>14.36</td><td>42.99</td><td>24.36</td><td>9.15</td><td class="oracle-cmp"><strong>+18.63</strong><small>7 / 2 / 1</small></td><td class="oracle-cmp"><strong>+15.22</strong><small>8 / 1 / 1</small></td><td class="oracle-cmp"><strong>−28.64</strong><small>1 / 0 / 9</small></td></tr>
</tbody></table></div>

### 生成元モデルの自己評価

下表ではマスクを生成したモデル自身がA・B・Cを評価します。生成モデルごとに評価器が変わるため、評価器を固定した上表をモデル間比較の基準にします。

<div class="table-scroll oracle-table-wrap" role="region" aria-label="生成元モデルの自己評価" tabindex="0">
<table class="oracle-cer-table"><thead><tr><th scope="col" rowspan="2">生成モデル</th><th scope="col" rowspan="2">方式</th><th scope="col" rowspan="2">有効／予定</th><th scope="colgroup" colspan="4">CER（%）</th><th scope="colgroup" colspan="3">対応差（pp）と件数</th></tr>
<tr><th scope="col">mixture</th><th scope="col">A</th><th scope="col">B</th><th scope="col">C</th><th scope="col">A − B</th><th scope="col">B − C</th><th scope="col">mixture − A</th></tr></thead><tbody>
<tr><th scope="row">CSJ Transformer</th><td>abs95</td><td>10/10</td><td>22.74</td><td>32.55</td><td>12.47</td><td>13.78</td><td class="oracle-cmp"><strong>+20.08</strong><small>7 / 3 / 0</small></td><td class="oracle-cmp"><strong>−1.31</strong><small>0 / 7 / 3</small></td><td class="oracle-cmp"><strong>−9.81</strong><small>0 / 2 / 8</small></td></tr>
<tr><th scope="row">CSJ Transformer</th><td>pos95</td><td>10/10</td><td>22.74</td><td>59.75</td><td>22.66</td><td>13.78</td><td class="oracle-cmp"><strong>+37.09</strong><small>10 / 0 / 0</small></td><td class="oracle-cmp"><strong>+8.88</strong><small>7 / 1 / 2</small></td><td class="oracle-cmp"><strong>−37.01</strong><small>0 / 0 / 10</small></td></tr>
<tr><th scope="row">CSJ Conformer</th><td>abs95</td><td>10/10</td><td>28.83</td><td>24.56</td><td>13.43</td><td>13.16</td><td class="oracle-cmp"><strong>+11.12</strong><small>7 / 3 / 0</small></td><td class="oracle-cmp"><strong>+0.27</strong><small>2 / 6 / 2</small></td><td class="oracle-cmp"><strong>+4.27</strong><small>4 / 5 / 1</small></td></tr>
<tr><th scope="row">CSJ Conformer</th><td>pos95</td><td>10/10</td><td>28.83</td><td>91.71</td><td>26.23</td><td>13.16</td><td class="oracle-cmp"><strong>+65.48</strong><small>10 / 0 / 0</small></td><td class="oracle-cmp"><strong>+13.06</strong><small>8 / 1 / 1</small></td><td class="oracle-cmp"><strong>−62.88</strong><small>0 / 0 / 10</small></td></tr>
<tr><th scope="row">LaboroTV Conformer</th><td>abs95</td><td>10/10</td><td>11.91</td><td>14.64</td><td>13.19</td><td>15.19</td><td class="oracle-cmp"><strong>+1.45</strong><small>2 / 7 / 1</small></td><td class="oracle-cmp"><strong>−2.00</strong><small>1 / 7 / 2</small></td><td class="oracle-cmp"><strong>−2.73</strong><small>1 / 7 / 2</small></td></tr>
<tr><th scope="row">LaboroTV Conformer</th><td>pos95</td><td>10/10</td><td>11.91</td><td>25.01</td><td>13.26</td><td>15.19</td><td class="oracle-cmp"><strong>+11.74</strong><small>8 / 2 / 0</small></td><td class="oracle-cmp"><strong>−1.93</strong><small>2 / 5 / 3</small></td><td class="oracle-cmp"><strong>−13.10</strong><small>1 / 1 / 8</small></td></tr>
<tr><th scope="row">Whisper large-v3</th><td>abs95</td><td>10/10</td><td>8.39</td><td>10.43</td><td>6.91</td><td>6.91</td><td class="oracle-cmp"><strong>+3.52</strong><small>3 / 7 / 0</small></td><td class="oracle-cmp"><strong>0.00</strong><small>0 / 10 / 0</small></td><td class="oracle-cmp"><strong>−2.03</strong><small>1 / 6 / 3</small></td></tr>
<tr><th scope="row">Whisper large-v3</th><td>pos95</td><td>10/10</td><td>8.39</td><td>27.65</td><td>9.74</td><td>6.91</td><td class="oracle-cmp"><strong>+17.91</strong><small>5 / 5 / 0</small></td><td class="oracle-cmp"><strong>+2.83</strong><small>2 / 8 / 0</small></td><td class="oracle-cmp"><strong>−19.26</strong><small>0 / 5 / 5</small></td></tr>
</tbody></table></div>

### 有効条件とIGの数値品質

- **波形と認識評価は80/80マスク条件で有効。** 40/40のIG計算と80/80のマスクを完了。マスク未定義、波形検算失敗、復号失敗、欠測はすべて0件です。完了単位のハッシュ、波形差の検査記録、文字誤り数・分母から復算したCERを照合しました。Reazon 80行と自己評価80行のすべてで、対応差・中央値・符号別件数が保存集計と一致しました。
- **IG数値品質は17/40計算で合格。** 1つの符号付きIGを2方式で使うため、34/80マスク条件が合格、46/80条件が未達です。上の全件表は波形検算と復号に成功した条件を収録しています。品質判定にはIGの補完性の残差を使い、絶対誤差が0.01以下、またはスコア変化の絶対値が10⁻⁶以上で相対誤差が10%以下を合格としました。

| 生成モデル | 品質合格／IG計算 | 品質未達 | 合格マスク／両方式 |
|---|---:|---:|---:|
| CSJ Transformer | 5/10 | 5 | 10/20 |
| CSJ Conformer | 6/10 | 4 | 12/20 |
| LaboroTV Conformer | 4/10 | 6 | 8/20 |
| Whisper large-v3 | 2/10 | 8 | 4/20 |

<details>
<summary>IG品質合格のみの参考集計（主評価・自己評価）</summary>
<p>モデルごとに2〜6発話です。同じモデルの2方式には同じ品質合格発話を使っています。</p>
<h4>主評価 Reazon CTC</h4>
<div class="table-scroll oracle-table-wrap" role="region" aria-label="主評価 Reazon CTC（IG品質合格のみ）" tabindex="0">
<table class="oracle-cer-table"><thead><tr><th scope="col" rowspan="2">生成モデル</th><th scope="col" rowspan="2">方式</th><th scope="col" rowspan="2">有効／予定</th><th scope="colgroup" colspan="4">CER（%）</th><th scope="colgroup" colspan="3">対応差（pp）と件数</th></tr>
<tr><th scope="col">mixture</th><th scope="col">A</th><th scope="col">B</th><th scope="col">C</th><th scope="col">A − B</th><th scope="col">B − C</th><th scope="col">mixture − A</th></tr></thead><tbody>
<tr><th scope="row">CSJ Transformer</th><td>abs95</td><td>5/10</td><td>11.92</td><td>16.40</td><td>6.55</td><td>6.55</td><td class="oracle-cmp"><strong>+9.85</strong><small>5 / 0 / 0</small></td><td class="oracle-cmp"><strong>0.00</strong><small>0 / 5 / 0</small></td><td class="oracle-cmp"><strong>−4.48</strong><small>0 / 1 / 4</small></td></tr>
<tr><th scope="row">CSJ Transformer</th><td>pos95</td><td>5/10</td><td>11.92</td><td>32.07</td><td>12.20</td><td>6.55</td><td class="oracle-cmp"><strong>+19.86</strong><small>5 / 0 / 0</small></td><td class="oracle-cmp"><strong>+5.66</strong><small>3 / 2 / 0</small></td><td class="oracle-cmp"><strong>−20.15</strong><small>0 / 0 / 5</small></td></tr>
<tr><th scope="row">CSJ Conformer</th><td>abs95</td><td>6/10</td><td>12.29</td><td>13.84</td><td>8.44</td><td>9.06</td><td class="oracle-cmp"><strong>+5.39</strong><small>5 / 1 / 0</small></td><td class="oracle-cmp"><strong>−0.62</strong><small>0 / 5 / 1</small></td><td class="oracle-cmp"><strong>−1.55</strong><small>1 / 3 / 2</small></td></tr>
<tr><th scope="row">CSJ Conformer</th><td>pos95</td><td>6/10</td><td>12.29</td><td>31.18</td><td>14.48</td><td>9.06</td><td class="oracle-cmp"><strong>+16.70</strong><small>6 / 0 / 0</small></td><td class="oracle-cmp"><strong>+5.42</strong><small>3 / 3 / 0</small></td><td class="oracle-cmp"><strong>−18.89</strong><small>0 / 0 / 6</small></td></tr>
<tr><th scope="row">LaboroTV Conformer</th><td>abs95</td><td>4/10</td><td>16.61</td><td>20.11</td><td>12.52</td><td>13.44</td><td class="oracle-cmp"><strong>+7.59</strong><small>4 / 0 / 0</small></td><td class="oracle-cmp"><strong>−0.93</strong><small>0 / 3 / 1</small></td><td class="oracle-cmp"><strong>−3.50</strong><small>0 / 2 / 2</small></td></tr>
<tr><th scope="row">LaboroTV Conformer</th><td>pos95</td><td>4/10</td><td>16.61</td><td>18.99</td><td>14.12</td><td>13.44</td><td class="oracle-cmp"><strong>+4.87</strong><small>2 / 1 / 1</small></td><td class="oracle-cmp"><strong>+0.68</strong><small>1 / 3 / 0</small></td><td class="oracle-cmp"><strong>−2.38</strong><small>1 / 2 / 1</small></td></tr>
<tr><th scope="row">Whisper large-v3</th><td>abs95</td><td>2/10</td><td>10.68</td><td>12.53</td><td>7.73</td><td>7.73</td><td class="oracle-cmp"><strong>+4.79</strong><small>2 / 0 / 0</small></td><td class="oracle-cmp"><strong>0.00</strong><small>0 / 2 / 0</small></td><td class="oracle-cmp"><strong>−1.85</strong><small>0 / 1 / 1</small></td></tr>
<tr><th scope="row">Whisper large-v3</th><td>pos95</td><td>2/10</td><td>10.68</td><td>20.59</td><td>14.71</td><td>7.73</td><td class="oracle-cmp"><strong>+5.88</strong><small>1 / 1 / 0</small></td><td class="oracle-cmp"><strong>+6.97</strong><small>1 / 0 / 1</small></td><td class="oracle-cmp"><strong>−9.91</strong><small>1 / 0 / 1</small></td></tr>
</tbody></table></div>
<h4>生成元モデルの自己評価</h4>
<div class="table-scroll oracle-table-wrap" role="region" aria-label="生成元モデルの自己評価（IG品質合格のみ）" tabindex="0">
<table class="oracle-cer-table"><thead><tr><th scope="col" rowspan="2">生成モデル</th><th scope="col" rowspan="2">方式</th><th scope="col" rowspan="2">有効／予定</th><th scope="colgroup" colspan="4">CER（%）</th><th scope="colgroup" colspan="3">対応差（pp）と件数</th></tr>
<tr><th scope="col">mixture</th><th scope="col">A</th><th scope="col">B</th><th scope="col">C</th><th scope="col">A − B</th><th scope="col">B − C</th><th scope="col">mixture − A</th></tr></thead><tbody>
<tr><th scope="row">CSJ Transformer</th><td>abs95</td><td>5/10</td><td>21.89</td><td>35.20</td><td>11.06</td><td>12.88</td><td class="oracle-cmp"><strong>+24.14</strong><small>4 / 1 / 0</small></td><td class="oracle-cmp"><strong>−1.82</strong><small>0 / 3 / 2</small></td><td class="oracle-cmp"><strong>−13.31</strong><small>0 / 0 / 5</small></td></tr>
<tr><th scope="row">CSJ Transformer</th><td>pos95</td><td>5/10</td><td>21.89</td><td>66.69</td><td>18.35</td><td>12.88</td><td class="oracle-cmp"><strong>+48.35</strong><small>5 / 0 / 0</small></td><td class="oracle-cmp"><strong>+5.47</strong><small>4 / 0 / 1</small></td><td class="oracle-cmp"><strong>−44.81</strong><small>0 / 0 / 5</small></td></tr>
<tr><th scope="row">CSJ Conformer</th><td>abs95</td><td>6/10</td><td>31.65</td><td>24.98</td><td>14.24</td><td>14.83</td><td class="oracle-cmp"><strong>+10.74</strong><small>5 / 1 / 0</small></td><td class="oracle-cmp"><strong>−0.59</strong><small>1 / 3 / 2</small></td><td class="oracle-cmp"><strong>+6.67</strong><small>3 / 2 / 1</small></td></tr>
<tr><th scope="row">CSJ Conformer</th><td>pos95</td><td>6/10</td><td>31.65</td><td>99.28</td><td>30.89</td><td>14.83</td><td class="oracle-cmp"><strong>+68.39</strong><small>6 / 0 / 0</small></td><td class="oracle-cmp"><strong>+16.06</strong><small>5 / 0 / 1</small></td><td class="oracle-cmp"><strong>−67.63</strong><small>0 / 0 / 6</small></td></tr>
<tr><th scope="row">LaboroTV Conformer</th><td>abs95</td><td>4/10</td><td>15.13</td><td>19.18</td><td>16.48</td><td>20.01</td><td class="oracle-cmp"><strong>+2.70</strong><small>1 / 3 / 0</small></td><td class="oracle-cmp"><strong>−3.53</strong><small>1 / 2 / 1</small></td><td class="oracle-cmp"><strong>−4.05</strong><small>0 / 3 / 1</small></td></tr>
<tr><th scope="row">LaboroTV Conformer</th><td>pos95</td><td>4/10</td><td>15.13</td><td>25.31</td><td>17.15</td><td>20.01</td><td class="oracle-cmp"><strong>+8.16</strong><small>3 / 1 / 0</small></td><td class="oracle-cmp"><strong>−2.85</strong><small>1 / 2 / 1</small></td><td class="oracle-cmp"><strong>−10.19</strong><small>0 / 1 / 3</small></td></tr>
<tr><th scope="row">Whisper large-v3</th><td>abs95</td><td>2/10</td><td>13.29</td><td>14.71</td><td>5.88</td><td>5.88</td><td class="oracle-cmp"><strong>+8.82</strong><small>1 / 1 / 0</small></td><td class="oracle-cmp"><strong>0.00</strong><small>0 / 2 / 0</small></td><td class="oracle-cmp"><strong>−1.42</strong><small>1 / 0 / 1</small></td></tr>
<tr><th scope="row">Whisper large-v3</th><td>pos95</td><td>2/10</td><td>13.29</td><td>16.23</td><td>13.29</td><td>5.88</td><td class="oracle-cmp"><strong>+2.94</strong><small>1 / 1 / 0</small></td><td class="oracle-cmp"><strong>+7.41</strong><small>1 / 1 / 0</small></td><td class="oracle-cmp"><strong>−2.94</strong><small>0 / 1 / 1</small></td></tr>
</tbody></table></div>
</details>



<h2 id="conclusion">観察されたことと次の検証</h2>

**観察。** このReazon・発話セットでは、A→Bで残った雑音を理想的に除くと8群すべてで平均CERが下がり、B→Cで選択が落とした声を戻すとpos95の4群で平均CERが下がりました。abs95からpos95に変えると、4モデルすべてで雑音残留率が下がり、声の損失率、AのCER、A→Bの改善幅はいずれも増えました。CSJ Transformerのabs95ではB→Cが10/10発話で同値でしたが、元の声のパワーの4.88%は選択で失われています。CERが変わらない発話でも、残留雑音の物理量は図2のパワー率で評価でき、Rの波形で何が残ったかを確かめられます。

**解釈の範囲。** Bを作るには混合前の声が必要です。この実験のA→Bは、混合音だけを入力とする実運用から独立した理想条件での診断です。10発話を各群で繰り返し比較した探索例で、雑音はkitchen・traffic・pink・river・whiteが各2件（前2種は0 dB、後3種は10 dB）です。abs95とpos95の差には保持面積の差が含まれ、面積と寄与の符号の効果はこの比較では分離していません。

**次の検証案。** 同じ発話・生成モデルで保持セル数を揃えた対照を置き、残留雑音・声損失・対応CERを比較します。発話数を増やし、同じ雑音内でSNRを振ると、今回の変化が続く条件と、雑音種・SNRによる違いを調べられます。

[実験結果一覧に戻る](../../../../../ASR/whisper_ig_reconstruction/notes/research_hub/results.html)
