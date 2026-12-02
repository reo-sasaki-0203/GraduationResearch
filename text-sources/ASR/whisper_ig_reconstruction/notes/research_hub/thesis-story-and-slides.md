# 卒業研究の全体構成と発表スライド案：なぜ行い、何を測り、何が分かったか

<div class="jump-banner">
<div>
<strong>11月25日12:00以降の個別実験まとめと相互参照できます</strong><br>
<span>直近の完了実験（10段階SNR拡張・10種XAI本実験を含む）の詳細数値は、まとめページからも確認できます。</span>
</div>
<a class="jump-btn" href="summary-20261125.md">← 11/25以降の実験まとめへ戻る</a>
</div>

<div class="meta-banner">
<p><strong>このページの位置づけ：</strong>2026年10月の主実験（1,000発話）から 2026年12月01日 14:52（日本時間・全パイプライン完了、15:40確認）までの<strong>完了した全実験（Phase 3・Phase 4両方の −15〜+30 dB・10段階SNR拡張、および採用保持率 97%/90% による4モデル×10種XAI本実験の全段階完了結果を含む）</strong>を踏まえ、<strong>① 卒業研究全体を一本の筋道として理解できるストーリー整理</strong> と、<strong>② 音声認識（ASR）や説明可能AI（XAI）に詳しくない聴衆に向けた研究発表スライド構成案</strong> をまとめたページです。（※スマートフォンからも全図表・実測グラフをそのまま閲覧・タップ拡大できます）</p>
<p><strong>記述の原則：</strong>研究目的と仮説の枠組みは本人の発表資料（<code>seminar-20261125-v2</code> 等）に基づき、全体の章立て・スライド配分は確定した保存済み実測結果を踏まえた構成案として整理しています。本ページのグラフ・図表はすべて完了済みの実測値に基づいており、未実施手法（伝播規則未検証の DeepLIFT/LRP）や手動聴取確認などの残課題は実測完了分と明確に区別して記載しています。</p>
</div>

<ul>
<li><a href="#part1">第1部：3分でつかむ「私の卒業研究」の全体像（背景・3つの問い・全体の流れ）</a></li>
<li><a href="#part2">第2部：各実験の「なぜ行ったか → 何を測ったか → 結果と読み方」（全5フェーズ）</a></li>
<li><a href="#part3">第3部：研究発表のスライド構成案（本編18枚＋質疑応答用Appendix）</a></li>
</ul>

---

<h2 id="part1">第1部：3分でつかむ「私の卒業研究」の全体像</h2>

### 1. 私はなぜこの研究を始めたのか（出発点の問い）

駅のホームや街角、台所など、日常の音声にはさまざまな**雑音（ノイズ）**が混ざっています。雑音を取り除く既存のAIモデル（たとえば <strong>DeepFilterNet3</strong>）は、「人間が耳で聞いてきれいな音」を作るのが得意です。ところが、そうしてきれいにした音を**音声認識AI（ASR：音声を自動で文字に起こすAI）**に入れると、雑音と一緒に「文字を判別するための微細な声の手がかり」まで削られてしまい、**かえって文字起こしの誤字が増える**という現象が起きます。

そこで本研究では、発想を逆転させました。

<div class="slide-headline">
【本研究の出発点】「人間にとってきれいな音」を別に作るのではなく、<strong>文字起こしAI（ASR）自身が『入力音声のどこを手がかりに文字を判断したか』を説明手法（XAI）で調べ、その重要な部分だけを残して音を作り直せば、発話の手がかりを損なわずに雑音を抑えられるのではないか？</strong>
</div>

### 2. 専門用語を使わずに見る「3つの検証の問い」

この大きなアイデアが本当に成り立つかを確かめるため、卒業研究全体を次の**3つの問い**に分解して順番に検証しました。

<div class="glossary-grid">
<div class="glossary-item">
<strong>問いA（場所の問い）：本当に「声」の場所を見ているか？</strong>
文字起こしAIが「重要だ」と判定した時間・音の高さの区画には、本当に雑音よりも<strong>人間の声の成分</strong>が多く含まれているのか？
</div>
<div class="glossary-item">
<strong>問いB（雑音除去・認識改善の問い）：残せば文字起こしは良くなるか？</strong>
重要な区画を残して音を作り直したとき、<strong>どんなXAI手法・どんなASRモデル・どんな雑音の強さ・どれくらい残す設定</strong>なら、元の雑音入り音声より誤字（CER）が減るのか？
</div>
<div class="glossary-item">
<strong>問いC（単語抽出の問い）：1単語だけを取り出せるか？</strong>
文全体ではなく「特定の1単語」への重要度を調べれば、<strong>その単語を発音している時間帯</strong>に重要度が集中し、その単語の音声だけを取り出せるのか？
</div>
</div>

### 3. 前の実験の「謎」が次の実験を生んだ5段階の流れ

本研究は最初から結論が決まっていたわけではなく、**「実験してみたら予想外の現象（謎）が見つかり、その原因を1つずつ切り分けるために次の対照実験を設計した」** という5段階のサイクルで進んでいます。

<div class="roadmap-grid">
<div class="roadmap-lane">
<h3>前半：壁の発見と原因の切り分け（Phase 1〜3）</h3>
<div class="roadmap-step">
<strong><a href="#phase1">Phase 1：初期1,000件の検証と「逆転の謎」</a></strong> <span class="st-badge st-done">完了</span><br>
Whisper＋IGで音を作り直すと、見た目の音は元音声に近づくのに、<strong>文字誤り率（CER）は悪化</strong>した（既存ノイズ除去モデルでも別ASRでも悪化）。「なぜ？」からすべてが始まった。
</div>
<div class="roadmap-step">
<strong><a href="#phase2">Phase 2：場所選びの検証（声の優勢度）</a></strong> <span class="st-badge st-done">完了</span><br>
「IGが雑音を誤って選んだせい？」を検証 → <strong>否（声は優先して選べていた：保持差 +14.29 pp）</strong>。原因は場所ではなく「残し方・条件」にあると判明。
</div>
<div class="roadmap-step">
<strong><a href="#phase3">Phase 3：手法・モデル・雑音強度の切り分け（10段階SNR拡張完了）</a></strong> <span class="st-badge st-done">完了</span><br>
①スコアを強く動かす遮蔽でも60%保持ではCER悪化（削りすぎの害）。②<strong>強雑音（−5 dB）×旧世代ASR（LaboroTV）でCER −3.99 pp 改善</strong>。③<strong>−15〜+30 dB の全10段階SNRで正IG・絶対IGが声の位置に集中</strong>。
</div>
</div>
<div class="roadmap-lane">
<h3>後半：最適設定での最終検証と単語抽出の解明（Phase 4〜5）</h3>
<div class="roadmap-step">
<strong><a href="#phase4">Phase 4：10種XAIの最適保持率選定と横断本実験（10段階SNR拡張完了）</a></strong> <span class="st-badge st-done">完了</span><br>
90〜97%保持で4モデル×10手法を比較した結果、<strong>再構成CERでは「絶対IG 97%」が全10手法中最良</strong>（他9手法は +5.61〜+16.62 pp 悪化、白色 −5 dB×LaboroTVで <strong>−7.10 pp 改善</strong>、10段階SNRでも強雑音域で改善・高SNRで悪化なし）。一方、<strong>声優勢度との相関・10段階追従では「SHAP」が首位</strong>（相関 0.681・追従 +0.150）となり役割の違いが判明。
</div>
<div class="roadmap-step">
<strong><a href="#phase5">Phase 5：単語ごとの発音位置集中と音声抽出</a></strong> <span class="st-badge st-done">完了（手動聴取のみ残課題）</span><br>
単語別IGでは時間全体に広がった（1.4〜1.8倍）が、10手法を比較すると <strong>Occlusion・SHAP・LIMEは発話区間に3.3〜3.5倍鋭く集中</strong>！「位置特定」と「音声切り出し」の違いを解明。
</div>
</div>
</div>

---

<h2 id="part2">第2部：各実験の「なぜ行ったか → 何を測ったか → 結果と読み方」</h2>

ここでは卒業研究を構成する全5フェーズについて、専門知識がなくても追えるよう同じ3ステップで整理します。

<section class="exp-card" id="phase1">
<div class="exp-head">
<span class="exp-meta">Phase 1（出発点の検証） · 2026年10月〜11月17日完了 · 関連: <a href="main1000-results.md">1000件統合比較</a> / <a href="positive-ig95.md">正IG95</a> / <a href="cross-asr.md">別ASR評価</a></span>
<h2>Phase 1：Whisper＋IGによる1,000発話の再構成と、既存ノイズ除去・別ASRとの比較 <span class="st-badge st-done">完了</span></h2>
</div>

<div class="qa-block qa-why">
<span class="qa-label">① 私はなぜこの実験を行ったのか</span>
<p>最初の目標は、代表的な高精度ASRである <strong>Whisper large-v3</strong> と代表的な説明手法 <strong>IG（Integrated Gradients）</strong> を使い、「文字起こしへの寄与が大きい上位95%の領域を残して音声を再構成すれば、雑音が減って文字起こし精度も上がるか」を大規模な1,000発話で確かめることでした。さらに、既存の専用ノイズ除去モデル（<strong>DeepFilterNet3</strong>）とどちらが良いか、プラス方向の寄与だけ（<strong>正IG95</strong>）なら改善するか、採点するAIを別のモデル（<strong>Reazon</strong>）に替えても同じ結果になるかを続けて検証しました。</p>
</div>

<div class="qa-block qa-what">
<span class="qa-label">② 何を確かめるために何を測ったのか</span>
<div class="slide-flow">
<ol class="slide-steps">
<li><strong>1,000件の混合音声を作成：</strong>きれいな日本語音声（JSUT 1,000発話）に、5種類の雑音（白色・ピンク・流水は +10 dB、交通・台所は 0 dB）を各200件混ぜる。</li>
<li><strong>4つの音声条件を比較：</strong>①元のきれいな音（<code>clear</code>）、②雑音入り（<code>mixture</code>）、③IGで寄与上位を残して作り直した音（<code>絶対IG95</code>・追加で <code>正IG95</code>）、④既存ノイズ除去AIを通した音（<code>DeepFilterNet3</code>）を用意する。</li>
<li><strong>「音の近さ」と「文字の正確さ」を両方測る：</strong>元音声とのスペクトログラムのズレ（<strong>メルMAE [dB]</strong>：小さいほど元音声に近い）と、文字起こしの誤字率（<strong>CER [%]</strong>：小さいほど正確、Whisperと独立評価器Reazonの両方で採点）を比較する。</li>
</ol>
<div class="flow-chain" aria-label="Phase 1の実験手順模式図">
<div class="flow-node node-input">元音声 1,000発話 ＋ 5種類の雑音 → ノイズ混合音声</div>
<div class="flow-down">↓</div>
<div class="flow-node node-xai">① IG再構成（絶対IG95 ／ 正IG95） vs ② DeepFilterNet3（既存ノイズ除去）</div>
<div class="flow-down">↓</div>
<div class="flow-node node-eval">物理的な音の近さ（メルMAE・SI-SDR）と 文字誤り率（Whisper / Reazon CER）を対比</div>
</div>
</div>
</div>

<div class="qa-block qa-result">
<span class="qa-label">③ 結果はどうだったか、どう読めばよいか</span>

<div class="slide-headline">
【結果】IG再構成も DeepFilterNet3 も、スペクトログラム上では元のきれいな音声に近づいた（メルMAEが減少した）にもかかわらず、肝心の文字誤り率（CER）は Whisper でも別ASR（Reazon）でも元の雑音入り音声より悪化した。正の寄与だけに絞った正IG95（保持面積 29.5%）ではさらに誤字が増えた。
</div>

<div class="fig-box">
<div class="fig-top">
<span class="fig-title">図P1（保存済み1,000発話平均）：「元音声との近さ（メルMAE）」と「文字誤り率（CER）」の逆転現象</span>
<span class="fig-tag tag-real">実測値（n=1,000、seminar-20261125-v2 15・17ページ対応）</span>
</div>
<div class="dual-panels">
<div class="chart-panel">
<h4>元音声とのズレ：メルMAE（dB・短いほど元音声に近い）</h4>
<p class="chart-sub">加工すると確実にズレが減り、見た目は元音声に近づく</p>
<div class="bar-row"><span class="bar-label">元音声 (clear)</span><div class="bar-track"><div class="bar-fill fill-clean" style="width:2%"></div></div><span class="bar-val">0.00 dB</span></div>
<div class="bar-row"><span class="bar-label">混合音</span><div class="bar-track"><div class="bar-fill fill-mix" style="width:100%"></div></div><span class="bar-val">16.40 dB</span></div>
<div class="bar-row"><span class="bar-label">絶対IG95再構成</span><div class="bar-track"><div class="bar-fill fill-ig" style="width:81%"></div></div><span class="bar-val">13.22 dB</span></div>
<div class="bar-row"><span class="bar-label">正IG95再構成</span><div class="bar-track"><div class="bar-fill fill-ig" style="width:81%"></div></div><span class="bar-val">13.35 dB</span></div>
<div class="bar-row"><span class="bar-label">DeepFilterNet3</span><div class="bar-track"><div class="bar-fill fill-xai" style="width:45%"></div></div><span class="bar-val">7.34 dB</span></div>
</div>
<div class="chart-panel">
<h4>文字誤り率 CER（Whisper ／ 独立評価器 Reazon）</h4>
<p class="chart-sub">短いほど正確。どの加工も「混合音」より誤字が増えている</p>
<div class="bar-row"><span class="bar-label">元音声 (clear)</span><div class="bar-track"><div class="bar-fill fill-clean" style="width:25%"></div></div><span class="bar-val">6.9% / 10.1%</span></div>
<div class="bar-row"><span class="bar-label">混合音</span><div class="bar-track"><div class="bar-fill fill-mix" style="width:28%"></div></div><span class="bar-val">7.7% / 13.6%</span></div>
<div class="bar-row"><span class="bar-label">絶対IG95再構成</span><div class="bar-track"><div class="bar-fill fill-bad" style="width:58%"></div></div><span class="bar-val">8.8% / 16.0%</span></div>
<div class="bar-row"><span class="bar-label">正IG95再構成</span><div class="bar-track"><div class="bar-fill fill-bad" style="width:100%"></div></div><span class="bar-val">12.1% / 27.6%</span></div>
<div class="bar-row"><span class="bar-label">DeepFilterNet3</span><div class="bar-track"><div class="bar-fill fill-bad" style="width:56%"></div></div><span class="bar-val">10.6% / 15.4%</span></div>
</div>
</div>
<div class="fig-guide">
<strong>🔍 どこに注目し、何を比較するか：</strong>左パネルで「混合音 → IG再構成 → DeepFilterNet3」とバーが短くなっている（元音声に近づいている）のに、右パネルでは逆に「混合音（7.7% / 13.6%）」が一番短く、加工した3条件はすべてバーが伸びている（誤字が増えている）対比に注目してください。<strong>「音響的に元音声へ近づくこと」と「AIが文字を正しく読めること」は一致しない</strong>という重要な事実が分かり、ここから「なぜIG再構成はうまくいかなかったのか？」を解き明かすPhase 2以降が始まりました。（※元64点IGの数値品質合格は287/1,000件であり、品質と加工の影響を切り分ける必要もありました。）
</div>
</div>

<div class="public-keep-media">
<figure class="rich-plot">
<a href="assets/thesis_plots/fig_p1_main1000_inversion.png"></a>
<figcaption><strong>卒論掲載体裁・厳密グラフ（図P1対応・n=1,000）：</strong>クリーン音・混合音・絶対IG95・正IG95・DFN3の全5条件について、(a) メルMAE [dB] と (b) Whisper / Reazon CER [%] を95%ブートストラップ信頼区間付きで対比（画像をタップすると原寸拡大できます）。</figcaption>
</figure>
<div class="rich-plot-grid">
<figure class="rich-plot">
<a href="../../results/comparisons/deepfilternet3/main1000_20261010_dfn3_v1/figures/overall_audio_asr_metrics.png"></a>
<figcaption><strong>原レポート実測グラフ（1,000件4条件）：</strong>メルMAE・SI-SDRでは改善するのに平均CERが悪化する逆転。</figcaption>
</figure>
<figure class="rich-plot">
<a href="../../results/comparisons/cross_asr/main1000_20261117_reazon_v1/plots/paired_cer_difference.png"></a>
<figcaption><strong>実測グラフ（別ASR評価）：</strong>0点線より右（正）が悪化。Whisperだけでなく独立評価器Reazonでも全加工条件でCERが悪化。</figcaption>
</figure>
</div>
</div>
</div>
</section>

<section class="exp-card" id="phase2">
<div class="exp-head">
<span class="exp-meta">Phase 2（問いA：場所の検証） · 2026年11月25日 午前完了 · 関連: <a href="source-dominance.md">声の優勢度1000件</a> / <a href="controlled-snr.md">混合比操作5組</a></span>
<h2>Phase 2：IGが選んだ場所に、本当に「人間の声」は集まっていたのか？ <span class="st-badge st-done">完了</span></h2>
</div>

<div class="qa-block qa-why">
<span class="qa-label">① 私はなぜこの実験を行ったのか</span>
<p>Phase 1で文字起こしが悪化したとき、最初に疑うべきなのは<strong>「そもそもIGが人間の声ではなく、雑音の部分を『重要だ』と勘違いして選んでいたのではないか？（問いAの失敗）」</strong>という点でした。実験用の混合音は「混ぜる前の声の波形」と「雑音の波形」が別々に保存されているため、どの時間・どの音の高さで声が強いかを正解データとして直接計算し、IGが本当に声を選べていたのかを確かめました。</p>
</div>

<div class="qa-block qa-what">
<span class="qa-label">② 何を確かめるために何を測ったのか</span>
<div class="slide-flow">
<ol class="slide-steps">
<li><strong>声の優勢度 $q$ の算出：</strong>各区画について、声のパワー $S$ と雑音のパワー $N$ から $q = S/(S+N)$ を計算する（0.5を超えればその区画は声が優勢）。</li>
<li><strong>同面積の対照マスクと比較（1,000発話）：</strong>IGマスクと同じ面積（平均62.5%）だけ区画を選ぶ「音のエネルギー上位マスク」「ランダムマスク」を用意し、<strong>保持差 $J$ ＝（声を残した割合 − 雑音を残した割合）</strong>を比較する。</li>
<li><strong>混合比の直接操作（5組×4段階SNR）：</strong>同じ声と雑音で音量比だけを −10, 0, +10, +20 dB に変えた20条件を新規作成し（128点IGで品質合格14/20）、SNRによる変化も確認する。</li>
</ol>
<div class="flow-chain" aria-label="Phase 2の声優勢度照合フロー図">
<div class="flow-node node-input">混ぜる前の「声パワー S」と「雑音パワー N」から局所的な声の優勢度 q を計算</div>
<div class="flow-down">↓</div>
<div class="flow-node node-xai">同じ面積（62.5%）を選ぶ3つのマスク：絶対IG95 ／ エネルギー上位 ／ ランダム</div>
<div class="flow-down">↓</div>
<div class="flow-node node-eval">① 優勢度 q とIGの順位相関 ρ ／ ② 雑音より声を何ポイント多く残したか（保持差 J）</div>
</div>
</div>
</div>

<div class="qa-block qa-result">
<span class="qa-label">③ 結果はどうだったか、どう読めばよいか</span>

<div class="slide-headline">
【結果】1,000発話平均で声の優勢度と絶対IGには正の順位相関（ρ = +0.308）があり、IGマスクは声の93.51%・雑音の79.22%を残して保持差 J = +14.29 ポイントを記録した。これは同面積のエネルギー上位（+4.49 pp）やランダム（−0.04 pp）を明確に上回る。つまり「IGは確かに声を優先して選べている（問いA＝Yes）」が、それでも「声を多く残せた発話ほどCERが改善する」関係は見られなかった。
</div>

<div class="fig-box">
<div class="fig-top">
<span class="fig-title">図P2（1,000発話・同一面積62.5%での比較）：マスクが雑音より声をどれだけ優先して残したか（成分保持差 J）</span>
<span class="fig-tag tag-real">実測値（n=1,000、95%信頼区間付き）</span>
</div>
<div class="dual-panels">
<div class="chart-panel">
<h4>成分保持差 J ＝ 声保持率 − 雑音保持率（大きいほど声を優先）</h4>
<p class="chart-sub">同じ面積を選んでも、IGは単純な音量順の3倍以上「声」を優先</p>
<div class="bar-row"><span class="bar-label">絶対IG95</span><div class="bar-track"><div class="bar-fill fill-ig" style="width:95%"></div></div><span class="bar-val">+14.29 pp</span></div>
<div class="bar-row"><span class="bar-label">エネルギー上位</span><div class="bar-track"><div class="bar-fill fill-mix" style="width:30%"></div></div><span class="bar-val">+4.49 pp</span></div>
<div class="bar-row"><span class="bar-label">ランダム</span><div class="bar-track"><div class="bar-fill fill-ctrl" style="width:2%"></div></div><span class="bar-val">−0.04 pp</span></div>
</div>
<div class="chart-panel">
<h4>実際の再構成波形の減衰量（発話内中央値の平均）</h4>
<p class="chart-sub">声が優勢な場所はほぼ保ち、雑音が優勢な場所を強く抑えている</p>
<div class="bar-row"><span class="bar-label">声優勢な区画</span><div class="bar-track"><div class="bar-fill fill-good" style="width:18%"></div></div><span class="bar-val">−0.51 dB</span></div>
<div class="bar-row"><span class="bar-label">雑音優勢な区画</span><div class="bar-track"><div class="bar-fill fill-bad" style="width:95%"></div></div><span class="bar-val">−2.85 dB</span></div>
<div class="bar-row"><span class="bar-label">全保持対照</span><div class="bar-track"><div class="bar-fill fill-clean" style="width:2%"></div></div><span class="bar-val">0.00 dB</span></div>
</div>
</div>
<div class="fig-guide">
<strong>🔍 どこに注目し、何を比較するか：</strong>左パネルの「絶対IG95（+14.29 pp）」と「エネルギー上位（+4.49 pp）」の差（+9.79 pp）に注目してください。ただ音が大きい場所を残すよりも、ASRの寄与度（IG）を使う方が明らかに人間の声を優先して捉えています（品質合格287件でも未達713件でも相関は 0.310 / 0.307 と一致）。つまり<strong>「場所選び自体は成功しているのに、0か1かで切り抜く加工や条件によって文字認識が損なわれている」</strong>と原因を1段深く絞り込むことができました。
</div>
</div>

<div class="public-keep-media">
<figure class="rich-plot">
<a href="assets/thesis_plots/fig_p2_dominance_attenuation.png"></a>
<figcaption><strong>卒論掲載体裁・厳密グラフ（図P2対応・n=1,000）：</strong>(a) 同面積3マスクの成分保持差 J の箱ひげ分布と平均±95%信頼区間、(b) IG再構成と全保持対照における声優勢 vs 雑音優勢区画の実波形利得変化 [dB]。</figcaption>
</figure>
<div class="rich-plot-grid">
<figure class="rich-plot">
<a href="../../results/analyses/source_dominance/main1000_20261125_v1/dominance.png"></a>
<figcaption><strong>実測グラフ（1,000件の声優勢度解析）：</strong>左は同面積マスク3種の保持差J、右は雑音群別の保持差とSI-SDR改善量の分布。</figcaption>
</figure>
<figure class="rich-plot">
<a href="../../results/analyses/advisor_extensions/20261125_v1/report-media/original-c-control.png"></a>
<figcaption><strong>実測グラフ（同一5組×4段階SNR操作）：</strong>同じ声と雑音でSNRを −10〜+20 dB に変えたときの優勢度相関とCER変化。</figcaption>
</figure>
</div>
</div>
</div>
</section>

<section class="exp-card" id="phase3">
<div class="exp-head">
<span class="exp-meta">Phase 3（問いB・問いA拡張：手法・モデル・10段階SNRの切り分け） · 2026年11月25日開始 〜 10段階SNR拡張まで完了 · 関連: <a href="advisor-followups.md">追試記録</a> / <a href="advisor-results.md">先行・追加3案（10段階SNR）</a></span>
<h2>Phase 3：寄与度手法の違い・複数ASR・雑音の強さ（−15〜+30 dB）による効果の切り分け <span class="st-badge st-done">完了</span></h2>
</div>

<div class="qa-block qa-why">
<span class="qa-label">① 私はなぜこの実験を行ったのか</span>
<p>Phase 2で「声の場所は選べている」と分かったため、次に確かめるべき疑問は3つありました。1つ目は<strong>「IG以外の重要度の測り方（区画を隠す遮蔽や勾配、別基準のIG）に変えれば再構成音は良くなるのか？」</strong>、2つ目は<strong>「Whisperは元から雑音に非常に強いため加工の恩恵が出にくく、もっと強い雑音（−5 dB）や雑音に弱い別世代のASRを生成側に使えば、実際に文字起こしが改善する場面があるのではないか？」</strong>、3つ目は<strong>「雑音が極めて強い −15 dB からほぼクリーンな +30 dB まで細かく音量比を変えたとき、正IGなどは一貫して人の声の位置に集まり追従するのか？」</strong>という点です。</p>
</div>

<div class="qa-block qa-what">
<span class="qa-label">② 何を確かめるために何を測ったのか</span>
<div class="slide-flow">
<ol class="slide-steps">
<li><strong>スコアへの効き方 vs 再構成CER（案①・追加①）：</strong>重要と判定した区画を弱めたときの認識スコア変化（<strong>介入AUC</strong>）と、上位60%を残して音に戻したときの<strong>波形MAE・Reazon CER</strong>を4種類の生成ASR（Whisper / CSJ Transformer / CSJ Conformer / LaboroTV）で比較する。</li>
<li><strong>強雑音〜弱雑音×複数ASRの交差（案②・追加②）：</strong>確認85発話（追加②は60発話）に白色・交通雑音を <strong>−5 dB（雑音が声より強い）・0 dB・+10 dB</strong> で混ぜ、生成に関わらない独立評価器 Reazon 等の ΔCER を測る。</li>
<li><strong>−15〜+30 dB（5 dB刻み・全10段階）での声優勢度相関と追従（追加③拡張）：</strong>新規30組（300混合）＋旧5組（50混合）で声の音量を組内固定したままSNRを10段階に変え、各SNR内での「声の優勢度 $q$ ↔ 寄与度」の順位相関 $\rho$・保持差 $J$ と、同一区画で声の割合が増えたときの寄与シェア追従相関を比較する。</li>
</ol>
<div class="flow-chain" aria-label="Phase 3の多角的切り分けフロー図">
<div class="flow-node node-input">変える3つの軸：① XAI手法 ／ ② 生成ASR（4種） ／ ③ 雑音の強さ（案② 3段階・追加③ −15〜+30 dB 10段階）</div>
<div class="flow-down">↓</div>
<div class="flow-node node-xai">介入AUC（説明としての効き方）・声優勢度相関 ρ と 再構成波形（音声加工としての性能）を分離測定</div>
<div class="flow-down">↓</div>
<div class="flow-node node-eval">独立評価器 Reazon の ΔCER（混合音より誤字が減る条件の実証）と 10段階SNR追従</div>
</div>
</div>
</div>

<div class="qa-block qa-result">
<span class="qa-label">③ 結果はどうだったか、どう読めばよいか</span>

<div class="slide-headline">
【結果】① スコアを最も強く動かす「遮蔽（介入AUC 0.628）」でも、上位60%だけ残す再構成では全モデルで波形MAEが下がる一方CERが大幅に悪化し、「60%保持は削りすぎ」と判明した。② 一方、雑音が非常に強い −5 dB 条件で LaboroTV 等のIGを使うと、独立評価器 Reazon の CER が混合音より平均 −3.99 ポイント（95%区間 −5.49〜−2.46 pp、白色雑音では −8.30 pp）明確に改善した。③ −15〜+30 dB（10段階）の検証では、正IG・絶対IGは全10段階すべてのSNRで声の位置に正の相関（Whisper正IG：0.313 → 0.567）と高い保持差 J を維持し、同一区画追従も正（+0.025 / +0.052）だったのに対し、非IG 3手法は −0.120〜−0.164 と逆向きに動いた。
</div>

<div class="fig-box">
<div class="fig-top">
<span class="fig-title">図P3：Phase 3で明らかになった「2つの対照的な事実」（確認59発話および確認85発話・510条件）</span>
<span class="fig-tag tag-real">実測値（詳細は summary-20261125 実験1・2）</span>
</div>
<div class="dual-panels">
<div class="chart-panel">
<h4>事実①：60%保持では「波形は近づくが誤字は増える」</h4>
<p class="chart-sub">Whisper 追加①（n=60）：混合音 CER 31.30% に対する結果</p>
<div class="bar-row"><span class="bar-label">全保持（逆変換のみ）</span><div class="bar-track"><div class="bar-fill fill-clean" style="width:43%"></div></div><span class="bar-val">CER 30.0%</span></div>
<div class="bar-row"><span class="bar-label">混合音（加工なし）</span><div class="bar-track"><div class="bar-fill fill-mix" style="width:45%"></div></div><span class="bar-val">CER 31.3%</span></div>
<div class="bar-row"><span class="bar-label">絶対IG（60%保持）</span><div class="bar-track"><div class="bar-fill fill-bad" style="width:77%"></div></div><span class="bar-val">CER 53.7%</span></div>
<div class="bar-row"><span class="bar-label">入力勾配（60%保持）</span><div class="bar-track"><div class="bar-fill fill-bad" style="width:84%"></div></div><span class="bar-val">CER 58.4%</span></div>
<div class="bar-row"><span class="bar-label">遮蔽（60%保持）</span><div class="bar-track"><div class="bar-fill fill-bad" style="width:100%"></div></div><span class="bar-val">CER 69.6%</span></div>
</div>
<div class="chart-panel">
<h4>事実②：強雑音（−5 dB）× 同面積IGでは明確に改善</h4>
<p class="chart-sub">案② 確認85発話：Reazon ΔCER（マイナス＝緑が混合音に勝利）</p>
<div class="bar-row"><span class="bar-label">LaboroTV (−5 dB)</span><div class="bar-track"><div class="bar-fill fill-good" style="width:80%"></div></div><span class="bar-val">−3.99 pp</span></div>
<div class="bar-row"><span class="bar-label">CSJ Trans (−5 dB)</span><div class="bar-track"><div class="bar-fill fill-good" style="width:67%"></div></div><span class="bar-val">−3.36 pp</span></div>
<div class="bar-row"><span class="bar-label">CSJ Conf (−5 dB)</span><div class="bar-track"><div class="bar-fill fill-good" style="width:66%"></div></div><span class="bar-val">−3.31 pp</span></div>
<div class="bar-row"><span class="bar-label">Whisper (−5 dB)</span><div class="bar-track"><div class="bar-fill fill-good" style="width:44%"></div></div><span class="bar-val">−2.19 pp</span></div>
<div class="bar-row"><span class="bar-label">全4種平均 (+10 dB)</span><div class="bar-track"><div class="bar-fill fill-bad" style="width:13%"></div></div><span class="bar-val">+0.62 pp</span></div>
</div>
</div>
<div class="fig-guide">
<strong>🔍 どこに注目し、何を比較するか：</strong>左パネルの「全保持（30.0%）」が混合音（31.3%）より悪化していないことから、<strong>音を画像にして戻す逆変換自体は悪犯人ではなく、「40%もの面積を一気にゼロにする削りすぎ（60%保持）」が声を壊していた</strong>ことが分かります。そして右パネルから、<strong>雑音が声より強い過酷な条件（−5 dB、特に定常的な白色雑音）では、実際に第三者ASR（Reazon）の文字起こしを改善できる</strong>という本研究初の明確なプラス効果が得られました。また下の10段階SNR実測グラフの通り、IGが声の位置を選ぶ性質は −15 dB〜+30 dB の全領域で一貫して成り立っています。
</div>
</div>

<div class="public-keep-media">
<figure class="rich-plot">
<a href="../../results/analyses/advisor_extensions/20261125_v1/report-media/additional-a-whisper.png"></a>
<figcaption><strong>厳密実測グラフ（図P3左・事実①対応, n=60）：</strong>上位60%保持における全11条件のReazon CERと波形MAE（全保持対照は劣化せず、60%保持でCERが大幅悪化）。</figcaption>
</figure>
<figure class="rich-plot">
<a href="assets/thesis_plots/fig_exp1b_snr_cross_asr_ci.png"></a>
<figcaption><strong>卒論掲載体裁・厳密グラフ（図P3右・事実②対応, n=85×6条件）：</strong>4生成ASRの3段階SNR別Reazon ΔCER（統一縦軸・95%信頼区間）と、強雑音 −5 dB の白色／交通雑音内訳。</figcaption>
</figure>
<div class="rich-plot-grid">
<figure class="rich-plot">
<a href="../../results/analyses/advisor_extensions/20261125_v1/report-media/original-a.png"></a>
<figcaption><strong>実測グラフ（案①）：</strong>介入AUCが高くても60%再構成ではCERが悪化。</figcaption>
</figure>
<figure class="rich-plot">
<a href="../../results/analyses/advisor_extensions/20261125_v1/report-media/original-b-snr.png"></a>
<figcaption><strong>実測グラフ（案②）：</strong>−5 dBでは全4生成ASRでReazon CERが混合音より改善（特にLaboroTV −3.99 pp）。</figcaption>
</figure>
</div>
<figure class="rich-plot">
<a href="../../results/analyses/advisor_extensions/20261125_v1/report-media/additional-c-pos-ig-snr10.png"></a>
<figcaption><strong>実測グラフ（追加③ −15〜+30 dB・10段階SNRの総括）：</strong>正IG（紫太線）と絶対IG（緑線）は全10段階すべてのSNRで声優勢度との高い正相関 ρ と成分保持差 J を維持しているのに対し、入力×勾配や遮蔽（60%保持）は高SNR側で負へ低下。</figcaption>
</figure>
</div>
</div>
</section>

<section class="exp-card" id="phase4">
<div class="exp-head">
<span class="exp-meta">Phase 4（最適保持率の特定と最終横断本実験・10段階SNR拡張） · 2026年11月28日開始 〜 12月1日 14:52 全計算完了 · 関連: <a href="advisor-xai-tuned.md">設定選定と本実験</a></span>
<h2>Phase 4：10種類のXAI手法の最適保持率選定と、採用設定での4モデル横断本実験（−15〜+30 dB 10段階拡張を含む） <span class="st-badge st-done">完了</span></h2>
</div>

<div class="qa-block qa-why">
<span class="qa-label">① 私はなぜこの実験を行ったのか</span>
<p>Phase 3で「上位60%保持は削りすぎだった」と分かったため、手法ごとの実力を公平に比べるには、まず<strong>「各手法で何%残せば一番文字誤りが少なくなるか」を本番とは別のデータで事前に決める</strong>必要がありました。あわせて比較対象を <strong>SHAP・LIME・SmoothGrad・Grad-CAM・Attention Rollout</strong> を含む計10種類のXAI手法へ広げ、選んだ最良設定（絶対IG 97%・正IG 97%・他8手法 90%保持）に揃えて追加①〜③の本実験（追加③は −15〜+30 dB・5 dB刻み10段階へ拡張）を実行し、<strong>「①絶対IGを上回るXAI手法はあるか」「②混合音より改善する条件はどこか」「③10段階のSNRすべてで声の優勢度への相関・追従は手法間でどう異なるか」</strong>を最終検証しました。</p>
</div>

<div class="qa-block qa-what">
<span class="qa-label">② 何を確かめるために何を測ったのか（全段階の完了内訳）</span>
<p>未使用の開発用10発話×4モデル（共通有効37組、Grad-CAM 35組）で保持率 30%〜97% を総当たり評価して採用設定を確定したのち、本実験の全段階（<code>tune</code>・<code>dev</code>・<code>confirm</code>・10段階 <code>old</code>・10段階 <code>new</code>・<code>observe</code> 1,000混合×4モデル＝4,000組、初期4段階出力も別保存で保全）をすべて完走し、保存データの検算・実測グラフ生成まで完了しました。</p>

<div class="stage-list" aria-label="Phase 4 全段階完了状況（2026-12-01 14:52 JST）">
<div class="stage-item">
<strong>1. <code>tune</code>（保持率選定）</strong>
<div class="stage-bar"><div class="stage-fill-done" style="width:100%"></div></div>
<span><strong>40 / 40 組 完了</strong>（100%）</span>
</div>
<div class="stage-item">
<strong>2. <code>dev</code>（条件選定）</strong>
<div class="stage-bar"><div class="stage-fill-done" style="width:100%"></div></div>
<span><strong>48 / 48 組 完了</strong>（288混合）</span>
</div>
<div class="stage-item">
<strong>3. <code>confirm</code>（追加①・②確認）</strong>
<div class="stage-bar"><div class="stage-fill-done" style="width:100%"></div></div>
<span><strong>240 / 240 組 完了</strong>（1,440混合）</span>
</div>
<div class="stage-item">
<strong>4. <code>old</code>（旧5組×10段階SNR）</strong>
<div class="stage-bar"><div class="stage-fill-done" style="width:100%"></div></div>
<span><strong>200 / 200 条件 完了</strong>（−15〜+30 dB）</span>
</div>
<div class="stage-item">
<strong>5. <code>new</code>（新30組×10段階SNR）</strong>
<div class="stage-bar"><div class="stage-fill-done" style="width:100%"></div></div>
<span><strong>1,200 / 1,200 条件 完了</strong>（−15〜+30 dB）</span>
</div>
<div class="stage-item">
<strong>6. <code>observe</code>（既存1,000混合）</strong>
<div class="stage-bar"><div class="stage-fill-done" style="width:100%"></div></div>
<span><strong>4,000 / 4,000 組 完了</strong>（100%）</span>
</div>
</div>

<div class="public-keep-media">
<div class="rich-plot-grid">
<figure class="rich-plot">
<a href="../../results/analyses/advisor_xai/20261128_tuned_v2/figures/settings-ig.png"></a>
<figcaption><strong>選定実測グラフ（IG 2手法）：</strong>97%保持で平均CERが最小化（絶対IG 33.39%）。</figcaption>
</figure>
<figure class="rich-plot">
<a href="../../results/analyses/advisor_xai/20261128_tuned_v2/figures/settings-others.png"></a>
<figcaption><strong>選定実測グラフ（非IG 8手法）：</strong>全8手法で90%保持が平均CER最小となり採用。</figcaption>
</figure>
</div>
</div>
</div>

<div class="qa-block qa-result">
<span class="qa-label">③ 結果はどうだったか、どう読めばよいか（選定・本実験・10段階SNRの全確定実測結果）</span>

<div class="slide-headline">
【本実験の確定結果】① 採用設定（IG 97%・他 90%）で確認発話（n=48、Grad-CAM n=44）を比較した結果、<strong>全10手法中で「絶対IG 97%」が最も文字誤り率が低く</strong>、他9手法はすべて +5.61〜+16.62 pp 有意に悪化した。② 強雑音の<strong>白色 −5 dB × LaboroTV × 絶対IG 97% で Reazon CER が −7.10 pp 改善</strong>し、新30組の10段階SNR（4モデル平均）でも絶対IG 97%は <strong>−15/−10/−5 dB で −4.34 / −6.14 / −2.70 pp 改善しつつ高SNR（+10〜+30 dB）でもほぼ悪化ゼロ（−0.32〜+0.53 pp）</strong> を維持した。③ <strong>声の優勢度との相関・10段階同一区画追従では「Permutation SHAP」が全10手法中トップ</strong>（既存1,000件相関 ρ = 0.681、10段階追従 ρ = +0.150）だったが、粗い区画単位で1割削るSHAPより、細かい1メルセル単位で累積97%を残す絶対IGの方が成分保持差 J（+12.56 pp vs +3.61 pp）と音の連続性に優れ、再構成CERで圧勝した。
</div>

<div class="fig-box">
<div class="fig-top">
<span class="fig-title">図P4-A（本実験・追加①＆追加②確定値）：絶対IG（97%）に対する各手法のCER差と、条件別のReazon ΔCER</span>
<span class="fig-tag tag-real">実測値（追加① 4モデル等重み n=48［Grad-CAM n=44］／ 追加② 360混合）</span>
</div>
<div class="dual-panels">
<div class="chart-panel">
<h4>追加①：絶対IG 97% との Reazon CER差（手法 − 絶対IG）</h4>
<p class="chart-sub">0 pp が絶対IGと同等。全9手法で99.5%区間下限まで正（絶対IGが最良）</p>
<div class="bar-row"><span class="bar-label">絶対IG (97%)</span><div class="bar-track"><div class="bar-fill fill-ig" style="width:3%"></div></div><span class="bar-val">基準 0.00 pp</span></div>
<div class="bar-row"><span class="bar-label">Rollout (90%)</span><div class="bar-track"><div class="bar-fill fill-bad" style="width:34%"></div></div><span class="bar-val">+5.61 pp</span></div>
<div class="bar-row"><span class="bar-label">Perm. SHAP (90%)</span><div class="bar-track"><div class="bar-fill fill-bad" style="width:42%"></div></div><span class="bar-val">+6.98 pp</span></div>
<div class="bar-row"><span class="bar-label">LIME (90%)</span><div class="bar-track"><div class="bar-fill fill-bad" style="width:48%"></div></div><span class="bar-val">+7.94 pp</span></div>
<div class="bar-row"><span class="bar-label">正IG (97%)</span><div class="bar-track"><div class="bar-fill fill-bad" style="width:54%"></div></div><span class="bar-val">+8.90 pp</span></div>
<div class="bar-row"><span class="bar-label">SmoothGrad (90%)</span><div class="bar-track"><div class="bar-fill fill-bad" style="width:55%"></div></div><span class="bar-val">+9.12 pp</span></div>
<div class="bar-row"><span class="bar-label">Saliency (90%)</span><div class="bar-track"><div class="bar-fill fill-bad" style="width:57%"></div></div><span class="bar-val">+9.52 pp</span></div>
<div class="bar-row"><span class="bar-label">Occlusion (90%)</span><div class="bar-track"><div class="bar-fill fill-bad" style="width:59%"></div></div><span class="bar-val">+9.86 pp</span></div>
<div class="bar-row"><span class="bar-label">Grad-CAM (90%)</span><div class="bar-track"><div class="bar-fill fill-bad" style="width:62%"></div></div><span class="bar-val">+10.30 pp</span></div>
<div class="bar-row"><span class="bar-label">Input×Grad (90%)</span><div class="bar-track"><div class="bar-fill fill-bad" style="width:100%"></div></div><span class="bar-val">+16.62 pp</span></div>
</div>
<div class="chart-panel">
<h4>絶対IG 97% の混合音比 Reazon ΔCER（負＝緑が混合音より改善）</h4>
<p class="chart-sub">確認割り当て平均では3モデルで混合音以下、白色 −5 dBや10段階強雑音で改善</p>
<div class="bar-row"><span class="bar-label">白色−5dB·LaboroTV</span><div class="bar-track"><div class="bar-fill fill-good" style="width:100%"></div></div><span class="bar-val">−7.10 pp</span></div>
<div class="bar-row"><span class="bar-label">新30組−10dB(4種平均)</span><div class="bar-track"><div class="bar-fill fill-good" style="width:86%"></div></div><span class="bar-val">−6.14 pp</span></div>
<div class="bar-row"><span class="bar-label">新30組−15dB(4種平均)</span><div class="bar-track"><div class="bar-fill fill-good" style="width:61%"></div></div><span class="bar-val">−4.34 pp</span></div>
<div class="bar-row"><span class="bar-label">白色−5dB·CSJ Conf</span><div class="bar-track"><div class="bar-fill fill-good" style="width:50%"></div></div><span class="bar-val">−3.57 pp</span></div>
<div class="bar-row"><span class="bar-label">白色−5dB·Whisper</span><div class="bar-track"><div class="bar-fill fill-good" style="width:37%"></div></div><span class="bar-val">−2.65 pp</span></div>
<div class="bar-row"><span class="bar-label">確認平均·Whisper</span><div class="bar-track"><div class="bar-fill fill-good" style="width:21%"></div></div><span class="bar-val">−1.46 pp</span></div>
<div class="bar-row"><span class="bar-label">確認平均·LaboroTV</span><div class="bar-track"><div class="bar-fill fill-good" style="width:16%"></div></div><span class="bar-val">−1.12 pp</span></div>
<div class="bar-row"><span class="bar-label">交通−5dB·Whisper</span><div class="bar-track"><div class="bar-fill fill-bad" style="width:36%"></div></div><span class="bar-val">+2.57 pp</span></div>
</div>
</div>
<div class="fig-guide">
<strong>🔍 どこに注目し、何を比較するか：</strong>左パネルを見ると、保持率を90%まで緩めても他手法はすべて絶対IG 97%より誤字が多くなっています（非IGで最良の Attention Rollout でも +5.61 pp、SHAP でも +6.98 pp）。また右パネルの通り、絶対IG 97%は確認割り当て条件で4モデルすべて同面積のエネルギー上位（Whisper 33.37% vs 絶対IG 29.84%）やランダムよりCERが低く、<strong>白色雑音 −5 dB × LaboroTV では −7.10 pp と統計的にも明確に混合音を上回りました</strong>。一方、非定常な交通 −5 dB では改善せず、また逆変換のみの「全保持NNLS対照（確認平均 −0.86〜−1.38 pp、新30組 −10 dB で −6.95 pp）」や白色 −5 dB での同面積エネルギー上位（−2.24〜−5.53 pp）も低下を示すため、「定常強雑音での帯域抑制とNNLS逆変換の平滑化が合わさった利得」として対照条件と併せて解釈するのが正確です。
</div>
</div>

<div class="public-keep-media">
<figure class="rich-plot">
<a href="assets/thesis_plots/fig_p4a_exp6_cer_ci.png"></a>
<figcaption><strong>卒論掲載体裁・厳密グラフ（図P4-A対応）：</strong>(a) 追加① 絶対IG 97% との4モデル等重み Reazon ΔCER差（99.5% Bonferroni信頼区間）、(b) Whisper絶対IG 97%の主要条件別 Reazon ΔCERと全保持（NNLS対照）の並列比較（95%信頼区間）。</figcaption>
</figure>
</div>

<div class="fig-box">
<div class="fig-top">
<span class="fig-title">図P4-B（本実験・追加③ 10段階SNR確定値）：「声の優勢度 q との相関・10段階追従」と「成分保持差 J」に見る SHAP と IG の役割の違い</span>
<span class="fig-tag tag-real">実測値（既存1,000混合 4モデル平均 ／ 新30組×10段階SNR＝300混合×4モデル平均）</span>
</div>
<div class="dual-panels">
<div class="chart-panel">
<h4>既存1,000混合：声優勢度 q ↔ 重要度の順位相関 ρ（4モデル平均）</h4>
<p class="chart-sub">どの区画に声があるかを当てる順位相関では SHAP が全10手法中1位</p>
<div class="bar-row"><span class="bar-label">Perm. SHAP</span><div class="bar-track"><div class="bar-fill fill-xai" style="width:100%"></div></div><span class="bar-val">+0.681</span></div>
<div class="bar-row"><span class="bar-label">LIME</span><div class="bar-track"><div class="bar-fill fill-xai" style="width:80%"></div></div><span class="bar-val">+0.544</span></div>
<div class="bar-row"><span class="bar-label">正IG</span><div class="bar-track"><div class="bar-fill fill-ig" style="width:77%"></div></div><span class="bar-val">+0.523</span></div>
<div class="bar-row"><span class="bar-label">絶対IG</span><div class="bar-track"><div class="bar-fill fill-ig" style="width:73%"></div></div><span class="bar-val">+0.494</span></div>
<div class="bar-row"><span class="bar-label">Occlusion</span><div class="bar-track"><div class="bar-fill fill-xai" style="width:53%"></div></div><span class="bar-val">+0.362</span></div>
<div class="bar-row"><span class="bar-label">Rollout</span><div class="bar-track"><div class="bar-fill fill-grad" style="width:51%"></div></div><span class="bar-val">+0.345</span></div>
<div class="bar-row"><span class="bar-label">Grad-CAM</span><div class="bar-track"><div class="bar-fill fill-grad" style="width:35%"></div></div><span class="bar-val">+0.239</span></div>
<div class="bar-row"><span class="bar-label">SmoothGrad</span><div class="bar-track"><div class="bar-fill fill-grad" style="width:25%"></div></div><span class="bar-val">+0.169</span></div>
<div class="bar-row"><span class="bar-label">Saliency</span><div class="bar-track"><div class="bar-fill fill-grad" style="width:16%"></div></div><span class="bar-val">+0.111</span></div>
<div class="bar-row"><span class="bar-label">Input×Grad</span><div class="bar-track"><div class="bar-fill fill-ctrl" style="width:5%"></div></div><span class="bar-val">+0.037</span></div>
</div>
<div class="chart-panel">
<h4>新30組(10段階SNR) 同一区画追従 ρ ／ 1,000混合の保持差 J</h4>
<p class="chart-sub">SHAPは10段階追従1位だが粗い区画のためJは小さく、IGはセル単位でJが大</p>
<div class="bar-row"><span class="bar-label">SHAP 10段階追従</span><div class="bar-track"><div class="bar-fill fill-good" style="width:75%"></div></div><span class="bar-val">+0.150</span></div>
<div class="bar-row"><span class="bar-label">絶対IG 10段階追従</span><div class="bar-track"><div class="bar-fill fill-good" style="width:30%"></div></div><span class="bar-val">+0.060</span></div>
<div class="bar-row"><span class="bar-label">正IG 10段階追従</span><div class="bar-track"><div class="bar-fill fill-good" style="width:30%"></div></div><span class="bar-val">+0.060</span></div>
<div class="bar-row"><span class="bar-label">Occlusion 追従</span><div class="bar-track"><div class="bar-fill fill-bad" style="width:56%"></div></div><span class="bar-val">−0.111</span></div>
<div class="bar-row"><span class="bar-label">正IG 保持差 J</span><div class="bar-track"><div class="bar-fill fill-ig" style="width:100%"></div></div><span class="bar-val">+27.88 pp</span></div>
<div class="bar-row"><span class="bar-label">絶対IG 保持差 J</span><div class="bar-track"><div class="bar-fill fill-ig" style="width:45%"></div></div><span class="bar-val">+12.56 pp</span></div>
<div class="bar-row"><span class="bar-label">Rollout 保持差 J</span><div class="bar-track"><div class="bar-fill fill-grad" style="width:22%"></div></div><span class="bar-val">+6.02 pp</span></div>
<div class="bar-row"><span class="bar-label">SHAP 保持差 J</span><div class="bar-track"><div class="bar-fill fill-xai" style="width:13%"></div></div><span class="bar-val">+3.61 pp</span></div>
</div>
</div>
<div class="fig-guide">
<strong>🔍 どこに注目し、何を比較するか：</strong>左パネルと右パネル上段では <strong>Permutation SHAP</strong> が声優勢度相関（+0.681）でも −15〜+30 dB・10段階の同一区画追従（+0.150）でもトップであり、「どこに声があるかを説明する力」が極めて高いことが分かります（正IG・絶対IGも全10段階で正相関を維持し、実出力利得の10段階追従は +0.695 / +0.614 と強く正に追従）。それにもかかわらず図P4-Aおよび下の10段階 ΔCER 曲線で <strong>絶対IG 97%</strong> が圧勝したのは、右パネル下段の<strong>保持差 J（絶対IG +12.56 pp vs SHAP +3.61 pp）</strong>の通り、SHAPやOcclusionが「4周波数×8時間」の粗いブロック単位で10%を丸ごと削るのに対し、絶対IGは<strong>1メルセル単位の細密な解像度</strong>で声の倍音構造に沿って累積97%を残せるためです。
</div>
</div>

<div class="public-keep-media">
<figure class="rich-plot">
<a href="assets/thesis_plots/fig_p4b_shap_vs_ig_roles.png"></a>
<figcaption><strong>卒論掲載体裁・厳密グラフ（図P4-B対応）：</strong>全10手法の4モデル平均と各モデル個別点を、(a) 既存1,000混合 声優勢度相関 ρ、(b) 新30組・10段階SNR 同一区画追従相関 ρ、(c) 既存1,000混合 声−雑音保持差 J [pp] の3軸で横並び比較。</figcaption>
</figure>
</div>

<p><strong>処理完了・失敗・数値品質の区別：</strong>全段階（<code>tune</code> 40組・<code>dev</code> 48組・<code>confirm</code> 240組・10段階 <code>old</code> 200モデル条件・10段階 <code>new</code> 1,200モデル条件・<code>observe</code> 4,000組）の計算が完了しました（対照を含む Reazon 評価有効延べ 103,491件、地図・再構成失敗 3,429件、評価器無出力等 0件、数値品質基準未達フラグ 861件。初期4段階の出力もそのまま保全。失敗は混合音での認識無出力・無マスク連合スコア不一致・Grad-CAMゼロ質量等であり、成功や0へ置き換えず分離集計。DeepLIFT・LRPは伝播規則未検証のため未実施）。全モデル・全条件の詳細表は <a href="advisor-xai-tuned.md">設定選定と本実験の詳細ページ</a> を参照してください。</p>

<div class="public-keep-media">
<figure class="rich-plot">
<a href="../../results/analyses/advisor_xai/20261128_tuned_v2/figures/snr10-exp6-overview.png"></a>
<figcaption><strong>実測グラフ（追加③ −15〜+30 dB・10段階SNRの総括）：</strong>上段は声優勢度 q ↔ 寄与度 相関 ρ（SHAP・正IG・絶対IGが高水準）、下段左は保持差 J（正IG・絶対IGが突出）、下段右は Reazon ΔCER（絶対IG 97%の緑太線が −15〜−5 dB で改善し高SNRでもほぼ悪化ゼロを維持）。</figcaption>
</figure>
<div class="rich-plot-grid">
<figure class="rich-plot">
<a href="../../results/analyses/advisor_xai/20261128_tuned_v2/figures/whisper.png"></a>
<figcaption><strong>実測グラフ（追加① Whisper）：</strong>絶対IG（<code>ig_abs</code>, 29.84%）と全保持（<code>full</code>, 30.00%）が最小CERとなり、他手法・同面積対照を上回る。</figcaption>
</figure>
<figure class="rich-plot">
<a href="../../results/analyses/advisor_xai/20261128_tuned_v2/figures/laborotv.png"></a>
<figcaption><strong>実測グラフ（追加① LaboroTV）：</strong>絶対IG（26.69%）が最小CERかつ ΔSI-SDR +1.17 dB と音響・認識の両面で最良。</figcaption>
</figure>
<figure class="rich-plot">
<a href="../../results/analyses/advisor_xai/20261128_tuned_v2/figures/dominance-observe.png"></a>
<figcaption><strong>実測グラフ（追加③ 既存1,000混合）：</strong>4生成ASRすべてで青バー（声優勢度↔寄与度相関 ρ）は SHAP が首位、次いで LIME・正IG・絶対IG。</figcaption>
</figure>
<figure class="rich-plot">
<a href="../../results/analyses/advisor_xai/20261128_tuned_v2/figures/dominance-new.png"></a>
<figcaption><strong>実測グラフ（追加③ 新30組・10段階同一区画追従）：</strong>10段階SNR上昇に対する寄与シェア追従（青）と実出力利得追従（橙）。</figcaption>
</figure>
</div>
<details>
<summary>4モデル別の10段階SNR曲線・残り2モデル（CSJ 2種）・旧5組の実測グラフ（計5枚）を開く</summary>
<div class="rich-plot-grid">
<figure class="rich-plot">
<a href="../../results/analyses/advisor_xai/20261128_tuned_v2/figures/snr10-exp6-qscore-models.png"></a>
<figcaption><strong>追加③ 4モデル別（声優勢度相関）：</strong>−15〜+30 dB における q ↔ 寄与度 順位相関 ρ の推移。</figcaption>
</figure>
<figure class="rich-plot">
<a href="../../results/analyses/advisor_xai/20261128_tuned_v2/figures/snr10-exp6-cer-models.png"></a>
<figcaption><strong>追加③ 4モデル別（Reazon ΔCER）：</strong>−15〜+30 dB における混合音比 ΔCER (pp) の推移。</figcaption>
</figure>
<figure class="rich-plot">
<a href="../../results/analyses/advisor_xai/20261128_tuned_v2/figures/csj_transformer.png"></a>
<figcaption><strong>追加① CSJ Transformer：</strong>10手法＋対照条件の Reazon CER・波形MAE・ΔSI-SDR。</figcaption>
</figure>
<figure class="rich-plot">
<a href="../../results/analyses/advisor_xai/20261128_tuned_v2/figures/csj_conformer.png"></a>
<figcaption><strong>追加① CSJ Conformer：</strong>絶対IG（29.67%）が混合音（30.35%）および他9手法を下回る。</figcaption>
</figure>
<figure class="rich-plot">
<a href="../../results/analyses/advisor_xai/20261128_tuned_v2/figures/dominance-old.png"></a>
<figcaption><strong>追加③ 旧5組（10段階SNR）：</strong>同一区画の寄与シェア・実出力利得のSNR追従相関。</figcaption>
</figure>
</div>
</details>
</div>
</div>
</section>

<section class="exp-card" id="phase5">
<div class="exp-head">
<span class="exp-meta">Phase 5（問いC：単語の発音区間集中と切り出し） · 2026年11月10日〜11月29日 06:41完了 · 関連: <a href="clean-word-ig.md">クリーン単語IG</a> / <a href="whole-word-ig.md">単語全体IG</a> / <a href="word-xai.md">単語区間XAI比較</a></span>
<h2>Phase 5：1つの単語に注目したとき、発音している時間帯を取り出せるか？ <span class="st-badge st-done">計算完了（手動聴取のみ未完）</span></h2>
</div>

<div class="qa-block qa-why">
<span class="qa-label">① 私はなぜこの実験を行ったのか</span>
<p>発話全体の雑音除去と並ぶもう1つの柱（問いC・<code>seminar-20261125-v2</code> の仮説②）として、<strong>「認識した文章の中の『特定の1単語（例：刺し傷、コーヒー）』だけを対象に寄与度を計算すれば、その単語を発音している時間帯だけに重要度が集まり、その単語の音声だけを切り出せるのではないか？」</strong>と考えました。最初にクリーン音声29語と雑音入り10音声148語で「単語別IG」を試し、そこで見つかった「時間方向への分散」の原因を突き止めるため、10種類のXAI手法すべてで単語区間への集中度を比較しました。</p>
</div>

<div class="qa-block qa-what">
<span class="qa-label">② 何を確かめるために何を測ったのか</span>
<div class="slide-flow">
<ol class="slide-steps">
<li><strong>単語スコアへの重要度計算：</strong>雑音入り10音声・148短単位（および4モデル共通1音声）で、先行文脈を固定したまま「対象語のトークン列」に対する10手法の重要度地図を計算する。</li>
<li><strong>発話区間への集中度（倍）：</strong>クリーン音声のCTCから自動推定した「その単語の発話区間（平均で発話長の約7%）」に重要度の何%が入ったかを測り、<strong>集中度 ＝ 区間内重要度率 ÷ 区間長割合</strong>（時間に一様なら <strong>1.0倍</strong>）を算出する。</li>
<li><strong>再構成波形の区間内／外残存率と対象語CER：</strong>採用保持率（IG 97%・他 90%）で再構成した音について、「対象語の区間内」と「区間外」にどれだけ音エネルギーが残るか、Reazon認識で対象語1語だけになるかを測る。</li>
</ol>
<div class="flow-chain" aria-label="Phase 5の単語集中度・抽出検証フロー図">
<div class="flow-node node-input">文中の1単語（例：「刺し傷」）の予測スコアだけに注目</div>
<div class="flow-down">↓</div>
<div class="flow-node node-xai">IG・勾配系（微分・経路積分） vs 摂動系（Occlusion / SHAP / LIME：区画を隠す）</div>
<div class="flow-down">↓</div>
<div class="flow-node node-eval">① 黄色帯（発話区間）への集中度（倍） ／ ② 再構成後の区間外エネルギー残存率</div>
</div>
</div>
</div>

<div class="qa-block qa-result">
<span class="qa-label">③ 結果はどうだったか、どう読めばよいか</span>

<div class="slide-headline">
【結果】① IGや勾配系では対象語区間への集中度が約 1.36〜1.81倍にとどまり発話全体へ広がったのに対し、区画を実際に隠す摂動系3手法（Occlusion 3.53倍・SHAP 3.43倍・LIME 3.34倍）は2倍以上鋭く発話区間に集中した。② ただし90〜97%保持の再構成ではどの手法でも区間外の音が約8割残るため、対象語単独の音声切り出しは0件だった。
</div>

<div class="fig-box">
<div class="fig-top">
<span class="fig-title">図P5（Whisper 10音声・有効83単位）：なぜIGでは広がり、摂動系XAIでは発話区間に集まったのか</span>
<span class="fig-tag tag-real">実測値（n=83、Grad-CAM n=73 · 地図失敗641件を分離記録）</span>
</div>
<div class="dual-panels">
<div class="chart-panel">
<h4>対象語の発話区間への集中度（1.00倍＝時間一様）</h4>
<p class="chart-sub">区画を隠して試す3手法（緑）だけが3倍超の鋭い集中を示す</p>
<div class="bar-row"><span class="bar-label">Occlusion</span><div class="bar-track"><div class="bar-fill fill-xai" style="width:100%"></div></div><span class="bar-val">3.53倍</span></div>
<div class="bar-row"><span class="bar-label">Perm. SHAP</span><div class="bar-track"><div class="bar-fill fill-xai" style="width:97%"></div></div><span class="bar-val">3.43倍</span></div>
<div class="bar-row"><span class="bar-label">LIME</span><div class="bar-track"><div class="bar-fill fill-xai" style="width:95%"></div></div><span class="bar-val">3.34倍</span></div>
<div class="bar-row"><span class="bar-label">Input × Grad</span><div class="bar-track"><div class="bar-fill fill-grad" style="width:42%"></div></div><span class="bar-val">1.49倍</span></div>
<div class="bar-row"><span class="bar-label">SmoothGrad</span><div class="bar-track"><div class="bar-fill fill-grad" style="width:40%"></div></div><span class="bar-val">1.40倍</span></div>
<div class="bar-row"><span class="bar-label">絶対IG（区画版）</span><div class="bar-track"><div class="bar-fill fill-ig" style="width:38%"></div></div><span class="bar-val">1.36倍</span></div>
<div class="bar-row"><span class="bar-label">Attn. Rollout</span><div class="bar-track"><div class="bar-fill fill-ctrl" style="width:28%"></div></div><span class="bar-val">1.00倍</span></div>
</div>
<div class="chart-panel">
<h4>再構成後の「区間内 ／ 区間外」エネルギー残存率</h4>
<p class="chart-sub">全体向けの90〜97%保持設定では、区間外の他語も8割残る</p>
<div class="bar-row"><span class="bar-label">Occlusion (90%)</span><div class="bar-track"><div class="bar-fill fill-mix" style="width:83%"></div></div><span class="bar-val">85% / 83%</span></div>
<div class="bar-row"><span class="bar-label">SHAP (90%)</span><div class="bar-track"><div class="bar-fill fill-mix" style="width:83%"></div></div><span class="bar-val">86% / 83%</span></div>
<div class="bar-row"><span class="bar-label">LIME (90%)</span><div class="bar-track"><div class="bar-fill fill-mix" style="width:81%"></div></div><span class="bar-val">85% / 81%</span></div>
<div class="bar-row"><span class="bar-label">絶対IG (97%)</span><div class="bar-track"><div class="bar-fill fill-ig" style="width:78%"></div></div><span class="bar-val">82% / 78%</span></div>
<div class="bar-row"><span class="bar-label">単語全体IG(134件)</span><div class="bar-track"><div class="bar-fill fill-ig" style="width:79%"></div></div><span class="bar-val">83% / 79%</span></div>
</div>
</div>
<div class="fig-guide">
<strong>🔍 どこに注目し、何を比較するか：</strong>左パネルで <strong>Occlusion・SHAP・LIME（約3.3〜3.5倍）</strong> と <strong>IG・勾配系（約1.4倍）</strong> の鮮やかな差に注目してください。Transformer型ASRは文全体の文脈を使って予測するため、微分（IG・勾配）をとると前後の時間帯にも広く寄与が流れます。しかし「実際にその時間帯の音を隠すと対象語の確率がどれだけ落ちるか（摂動系）」を測れば、<strong>モデルが対象語の発音位置をきちんと捉えている</strong>ことが分かります。一方、右パネルから、発話全体用の「90%保持」をそのまま使うと残り93%の時間帯も大半が残ってしまうため、<strong>「単語位置の特定（Occlusion/SHAPが有効）」と「単語音声の切り出し（狭い時間窓や全文との差分マスクが必要）」は役割を分けて設計すべき</strong>という明確な結論が得られます。（※Whisperで公式スコア照合差を超えた63単位×10手法＝630件＋Grad-CAM 11件の計641件は失敗として除外、またCTC自動境界の手動確認・聴取判定は残課題として明記します。）
</div>
</div>

<div class="public-keep-media">
<figure class="rich-plot">
<a href="../../results/comparisons/word_xai/mixed10_20261128_v1/concentration.png"></a>
<figcaption><strong>厳密実測グラフ（図P5左対応・Slide 14用メイン図）：</strong>10種類のXAI手法による発話区間への集中度分布（Occlusion・SHAP・LIMEが突出）。</figcaption>
</figure>
<figure class="rich-plot">
<a href="assets/thesis_plots/fig_exp5_word_xai_retention.png"></a>
<figcaption><strong>卒論掲載体裁・厳密グラフ（図P5右対応）：</strong>採用保持率（IG 97%・他 90%）での再構成後エネルギー残存率（発話区間内 vs 区間外）と対応差（95%ブートストラップ信頼区間、n=83 / Grad-CAM n=73）。</figcaption>
</figure>
<div class="rich-plot-grid">
<figure class="rich-plot">
<a href="../../results/comparisons/word_xai/mixed10_20261128_v1/coffee/occlusion.png"></a>
<figcaption><strong>実測グラフ（「コーヒー」Occlusion）：</strong>1回目（緑帯）・2回目（橙帯）の狙った方の区間に重要度が集中。</figcaption>
</figure>
<figure class="rich-plot">
<a href="../../results/comparisons/word_xai/mixed10_20261128_v1/coffee/ig_abs.png"></a>
<figcaption><strong>実測グラフ（「コーヒー」絶対IG）：</strong>微分・経路積分では文脈全体にわたって重要度が分散。</figcaption>
</figure>
</div>
</div>
</div>
</section>

---

<h2 id="part3">第3部：研究発表のスライド構成案（本編18枚＋質疑応答用Appendix）</h2>

上の卒業研究ストーリーを、**ASRやXAIに詳しくない先生・学生にも12〜15分程度で無理なく伝わる発表スライド**に落とし込んだ構成案です。既存の `seminar-20261125-v2` の図資産（導入図・評価指標図・2軸棒グラフ・「刺し傷」実例図）を活かしつつ、11月25日午後以降の新規成果を組み込んでいます。

### 発表全体を貫く3つの設計ルール

1. **1スライド＝1メッセージ（見出しの下に「このページの結論1文」を置く）：** 専門外の聴衆が途中で迷子にならないよう、`seminar-20261125-v2` の15・18ページと同様に、グラフの上にまず結論を平易な日本語で書きます。
2. **各実験パートは必ず「なぜ → 何を測ったか → 結果と読み方」のペアで見せる：** いきなり結果の表を出さず、前のスライドの疑問（「なぜ悪化したのか？」）を受けてから測定と結果を示します。
3. **複雑な数式や品質管理の明細は本編で口頭補足にとどめ、Appendixに完備する：** 本編では直感的な模式図を使い、積分点数（64/128/256点）や品質ゲート除外数の詳細は質疑応答用スライドで即答できるようにします。

---

### 【導入・手法パート】1〜6枚目（目安：約4分）

<div class="slide-plan-grid">
<div class="slide-card">
<div class="slide-card-top"><span class="slide-no">Slide 1 · 表紙</span><span class="slide-time">約0:20</span></div>
<h4>音声認識モデルの寄与度を用いた雑音下音声の再構成と評価（仮題）</h4>
<p class="slide-msg">副題例：XAI手法・認識器・雑音強度・単語区間集中の段階的検証</p>
<p class="slide-vis"><strong>載せる要素：</strong>研究タイトル、発表日、所属・氏名。</p>
<p class="slide-bridge">次へのつなぎ：「まず、なぜ音声認識モデルを使って雑音除去を考えたのか、背景からお話しします。」</p>
</div>

<div class="slide-card">
<div class="slide-card-top"><span class="slide-no">Slide 2 · 背景</span><span class="slide-time">約0:45</span></div>
<h4>背景：音声認識（ASR）と既存ノイズ除去のジレンマ</h4>
<p class="slide-msg">人間にとって「きれいに聞こえるノイズ除去」が、文字起こしAIにとっても読みやすいとは限らない。</p>
<p class="slide-vis"><strong>載せる図（既存2・3頁を発展）：</strong><code>雑音入り音声 → 既存ノイズ除去AI → 音はきれいになるが声の微細な手がかりも削られ誤字が増える</code> という課題イラスト。</p>
<p class="slide-bridge">次へのつなぎ：「そこで、文字起こしAI自身がどこを見ているかを逆に利用できないかと考えました。」</p>
</div>

<div class="slide-card is-key">
<div class="slide-card-top"><span class="slide-no">Slide 3 · 目的と3つの問い</span><span class="slide-time">約0:50</span></div>
<h4>研究目的と、本研究で検証する「3つの問い」</h4>
<p class="slide-msg">ASRが文字起こしに使う領域を残せば、発話情報を損なわずに雑音を抑えられるか？</p>
<p class="slide-vis"><strong>載せる図（既存5〜7頁を再整理）：</strong>3つの問いのボックス図。<br>・<strong>問いA：</strong>重要領域に「人間の声」は集まっているか？<br>・<strong>問いB：</strong>残して再構成すると文字誤り（CER）は減るか？<br>・<strong>問いC：</strong>1単語に注目すれば、その発音区間を取り出せるか？</p>
<p class="slide-bridge">次へのつなぎ：「この検証に使う『音の画像化』と『重要度の測り方』を1枚で説明します。」</p>
</div>

<div class="slide-card">
<div class="slide-card-top"><span class="slide-no">Slide 4 · 仕組みの導入</span><span class="slide-time">約0:50</span></div>
<h4>音を画像（メルスペクトログラム）にし、AIの注目箇所を測る2つのアプローチ</h4>
<p class="slide-msg">音を「時間×高さ」の画像に変え、①微分・積分で測る手法（IG等）と ②隠して試す手法（遮蔽・SHAP等）で重要箇所を調べる。</p>
<p class="slide-vis"><strong>載せる図（既存4・9頁を簡略化）：</strong>左にメルスペクトログラムの見方（横＝時間、縦＝高さ、明るさ＝強さ）、右に「無音から少しずつ足すIG」と「タイルを隠してスコア低下を見るOcclusion/SHAP」の直感イラスト（厳密式はAppendixへ）。</p>
<p class="slide-bridge">次へのつなぎ：「では、実際にどうやって音を作り直し、何で良し悪しを採点したかを説明します。」</p>
</div>

<div class="slide-card">
<div class="slide-card-top"><span class="slide-no">Slide 5 · 実験手順</span><span class="slide-time">約0:40</span></div>
<h4>検証の基本手順：再構成と「第三者AI」による公平な採点</h4>
<p class="slide-msg">雑音入り音声から重要領域を残して波形へ戻し、加工に関わっていない独立評価器（Reazon）でも採点する。</p>
<p class="slide-vis"><strong>載せる図（既存11〜12頁ベース）：</strong><code>元音声＋雑音 → 生成ASR（Whisper等4種）＋XAI → 重要領域を選択して波形再構成 → 評価器（Whisper / 独立Reazon）</code> の横流れ図。</p>
<p class="slide-bridge">次へのつなぎ：「評価では『音の近さ』と『文字の正確さ』の2つを必ずセットで測ります。」</p>
</div>

<div class="slide-card">
<div class="slide-card-top"><span class="slide-no">Slide 6 · 評価指標</span><span class="slide-time">約0:35</span></div>
<h4>何を測るか：① 文字誤り率（CER）と ② 元音声への物理的な近さ</h4>
<p class="slide-msg">見た目の音が元音声に近づいても文字が読めるとは限らないため、CERと音響誤差（MAE）・声保持差（J）を別々に測る。</p>
<p class="slide-vis"><strong>載せる図（既存13〜14頁を1枚に凝縮）：</strong>左に「今日は大学で発表がある」の具体例によるCER定義、右に元音声との差分（メルMAE / 波形MAE）の図。どちらも小さいほど良いことを明記。</p>
<p class="slide-bridge">次へのつなぎ：「まず最初の1,000発話の実験で、非常に興味深い逆転現象が見つかりました。」</p>
</div>
</div>

---

### 【結果パート①：発話全体の雑音除去（問いA・問いB）】7〜12枚目（目安：約5.5分）

<div class="slide-plan-grid">
<div class="slide-card is-key">
<div class="slide-card-top"><span class="slide-no">Slide 7 · 実験①（初期1,000件）</span><span class="slide-time">約1:00</span></div>
<h4>初期検証（1,000件）：元音声には近づいたが、文字誤り率（CER）は悪化した</h4>
<p class="slide-msg">Whisper＋IG95も既存ノイズ除去（DFN3）も、音のズレ（MAE）は減るのに Whisper・Reazon 両方で誤字が増えた。</p>
<p class="slide-vis"><strong>載せる図（既存15〜16頁ベース＋Reazon追記）：</strong>図P1の左右並列棒グラフ（左：メルMAE、右：CER）＋試聴1例。<strong>注目点：</strong>左右のバーの長さが逆転している箇所を矢印で強調。</p>
<p class="slide-bridge">次へのつなぎ：「なぜ誤字が増えたのか？①そもそも雑音を選んでいたのか、②条件や削り方が悪いのかを順番に切り分けました。」</p>
</div>

<div class="slide-card is-key">
<div class="slide-card-top"><span class="slide-no">Slide 8 · 実験②（問いAの回答）</span><span class="slide-time">約0:55</span></div>
<h4>原因切り分け①（問いA）：IGは雑音ではなく「人間の声」を選べていたか？</h4>
<p class="slide-msg">答えは Yes。1,000発話でも −15〜+30 dB の全10段階SNRでも、IGは一貫して「声」を優先保持していた（保持差 J = +14.29 pp）。</p>
<p class="slide-vis"><strong>載せる図（図P2 ＋ 追加③ 10段階SNRグラフ）：</strong>左に1,000件の保持差 J（IG +14.29 pp vs エネルギー +4.49 pp vs ランダム −0.04 pp）、右に −15〜+30 dB 全10段階で正IG・絶対IGが高い正相関を維持した推移図。<strong>注目点：</strong>場所選び自体は全SNRで成功していること。</p>
<p class="slide-bridge">次へのつなぎ：「声の場所は合っている。では、雑音の強さや生成に使うASRモデルを変えるとどうなるかを調べました。」</p>
</div>

<div class="slide-card is-key">
<div class="slide-card-top"><span class="slide-no">Slide 9 · 実験③（SNR×複数ASR）</span><span class="slide-time">約1:00</span></div>
<h4>原因切り分け②（問いB）：強い雑音（−5 dB）× 旧世代ASRでは明確にCERが改善</h4>
<p class="slide-msg">雑音が声より強い過酷な条件（−5 dB）で LaboroTV 等のIGを使うと、第三者AI（Reazon）の誤字が平均 3.99 ポイント減少した。</p>
<p class="slide-vis"><strong>載せる図（図1-B / 図P3右ベース）：</strong>SNR（−5 / 0 / +10 dB）× 4生成ASRの Reazon ΔCER 比較グラフ。<strong>注目点：</strong>+10 dB（微悪化）と −5 dB（全モデルで改善、特に白色雑音 −8.30 pp）の鮮やかな対比。</p>
<p class="slide-bridge">次へのつなぎ：「では、IG以外のXAI手法ならさらに良くなるのか？ここで『どれくらい残すか』の重要な問題が見えてきました。」</p>
</div>

<div class="slide-card">
<div class="slide-card-top"><span class="slide-no">Slide 10 · 実験④（削りすぎの発見と保持率選定）</span><span class="slide-time">約1:00</span></div>
<h4>原因切り分け③：「スコアへの効き方」と「削りすぎ」のトレードオフ（10手法選定）</h4>
<p class="slide-msg">認識スコアを強く動かす手法（遮蔽）でも4割削ると音が壊れる。全10手法とも「下位3〜10%だけ除く（90〜97%保持）」が最良と判明。</p>
<p class="slide-vis"><strong>載せる図（図1-A＋図3の統合）：</strong>左に「60%保持では波形MAEは減るがCERが60〜80%へ悪化」、右に「未使用10発話で90〜97%保持にすると全10手法でCERが20〜37ポイント低下」する比較図。</p>
<p class="slide-bridge">次へのつなぎ：「この最良保持率（IG 97%・他90%）に揃えて、4モデル×10手法を公平に比較した本実験の結果です。」</p>
</div>

<div class="slide-card is-key">
<div class="slide-card-top"><span class="slide-no">Slide 11 · 実験⑤（採用設定での本実験）</span><span class="slide-time">約1:00</span></div>
<h4>最適保持率（97% / 90%）での 4モデル × 10種XAI 横断比較（本実験の結論）</h4>
<p class="slide-msg">再構成CERでは「絶対IG 97%」が全10手法中最良（白色 −5 dB×LaboroTVで −7.10 pp 改善）。一方、声優勢度との相関・追従では「SHAP」が首位となり、解像度と用途の違いが判明。</p>
<p class="slide-vis"><strong>載せる図（確定した図P4-A ＋ 図P4-B）：</strong>左に確認発話での絶対IG比 ΔCER（他9手法は +5.61〜+16.62 pp 悪化、絶対IGは3モデル平均で混合音以下）、右に1,000件の声相関 ρ（SHAP 0.681 が1位）と保持差 J（1セル単位の絶対IG +12.56 pp vs 粗い区画のSHAP +3.61 pp）の対比図。</p>
<p class="slide-bridge">次へのつなぎ：「ここまでを一度まとめ、もう1つの問いである『単語ごとの抽出』へ移ります。」</p>
</div>

<div class="slide-card">
<div class="slide-card-top"><span class="slide-no">Slide 12 · 小括①</span><span class="slide-time">約0:35</span></div>
<h4>前半のまとめ：発話全体の雑音除去について分かったこと</h4>
<p class="slide-msg">①声の場所特定・追従はSHAPやIGで成立、②再構成には細密なセル単位の「絶対IG 97%」が最良、③定常強雑音（白色 −5 dB）で明確に認識改善。</p>
<p class="slide-vis"><strong>載せる図（既存17頁のパイプライン図を改良）：</strong>パイプラインの各矢印に「◎ 声の位置相関はSHAP(0.681)・IGで成功」「▲ 粗いタイル削除や強すぎるマスクがボトルネック」「◎ 細密な絶対IG 97% × 白色 −5 dB で CER −7.10 pp（先行案② −3.99 pp）改善」と結論ラベルを付けた整理図。</p>
<p class="slide-bridge">次へのつなぎ：「続いて3つ目の問い、『文全体ではなく1つの単語に注目したらその単語を取り出せるか』を検証します。」</p>
</div>
</div>

---

### 【結果パート②：単語単位の集中と切り出し（問いC）】13〜15枚目（目安：約3分）

<div class="slide-plan-grid">
<div class="slide-card">
<div class="slide-card-top"><span class="slide-no">Slide 13 · 実験⑥（単語別IG）</span><span class="slide-time">約1:00</span></div>
<h4>問いCの検証①：単語ごとのIGは発話区間に集まるか？（クリーン29語・雑音148語）</h4>
<p class="slide-msg">対象語の発話区間に平均 1.81倍集まるものの、残り88%の重要度は文全体へ分散し、再構成音には他の単語も約79%残った。</p>
<p class="slide-vis"><strong>載せる図（既存18〜19頁「刺し傷」実例 ＋ 図4の148語集計）：</strong>上段に「刺し傷」の黄色帯つき波形・メル実例、下段に雑音入り148語の平均配分バー（時間幅 6.9% に重要度 11.9%、区間外残存 79.4%）。</p>
<p class="slide-bridge">次へのつなぎ：「なぜ単語1語だけを対象にしたのに全体に広がったのか？10種類のXAI手法を比べて原因を調べました。」</p>
</div>

<div class="slide-card is-key">
<div class="slide-card-top"><span class="slide-no">Slide 14 · 実験⑦（10種XAIの単語集中比較）</span><span class="slide-time">約1:10</span></div>
<h4>問いCの検証②：区画を隠す摂動系XAI（Occlusion・SHAP・LIME）は3.3〜3.5倍鋭く集中！</h4>
<p class="slide-msg">モデルが単語の位置を知らないのではなく、微分（IG・勾配：約1.4倍）より「隠して試す摂動系（約3.5倍）」の方が発音位置を鋭く捉える。</p>
<p class="slide-vis"><strong>載せる図（図P5左の横棒グラフ ＋「コーヒー」第1・第2出現の切り替え例）：</strong>10手法の集中度バーの大きな段差に注目させる。文脈を使うモデルでは微分が前後へ流れるが、直接隠せば対象語区間が明確に浮かび上がることを説明。</p>
<p class="slide-bridge">次へのつなぎ：「では、集中度が3.5倍高い Occlusion を使えば単語の音声だけを切り出せたのでしょうか？」</p>
</div>

<div class="slide-card">
<div class="slide-card-top"><span class="slide-no">Slide 15 · 小括②</span><span class="slide-time">約0:50</span></div>
<h4>後半のまとめ：「単語の位置を見つけること」と「音だけを切り出すこと」は別の課題</h4>
<p class="slide-msg">集中度が3.5倍高くても、発話全体用の「90%保持」では区間外も83%残るため、位置特定と音声切り出しは分けて設計する必要がある。</p>
<p class="slide-vis"><strong>載せる図（図P5右＋設計指針の2段図）：</strong>「① どこで発音したか探す（局在化）→ Occlusion / SHAP が有効」と「② その音だけ残す（抽出）→ 90%保持ではなく狭い時間選択や全文マップとの差分が必要」の切り分け図。</p>
<p class="slide-bridge">次へのつなぎ：「最後に、研究全体の3つの問いに対する結論と今後の展望をまとめます。」</p>
</div>
</div>

---

### 【結論・展望パート】16〜18枚目 ＋ Appendix（目安：約2分）

<div class="slide-plan-grid">
<div class="slide-card is-key">
<div class="slide-card-top"><span class="slide-no">Slide 16 · 総括表</span><span class="slide-time">約0:45</span></div>
<h4>結論：3つの問いに対する回答まとめ</h4>
<p class="slide-msg">素朴な仮説がそのまま通らない原因を1つずつ実験で切り分け、手法ごとの適材適所（説明 vs 再構成）と成立条件を明らかにした。</p>
<p class="slide-vis"><strong>載せる表：</strong><br>・<strong>問いA（声の場所）：</strong>◎ 声優勢領域を優先保持（IG 保持差 J = +14.29 pp、10段階SNRでも全領域で正相関。1,000件の声順位相関では SHAP が ρ = 0.681 で首位）<br>・<strong>問いB（雑音除去）：</strong>◯ 再構成CERでは1セル単位で97%を残す<strong>絶対IG 97%が全10手法中最良</strong>。強雑音（−5 dB×LaboroTV）でCER −3.99 pp（白色 −5 dB では −7.10〜−8.30 pp）改善<br>・<strong>問いC（単語抽出）：</strong>◯ 位置特定は摂動系（Occlusion/SHAP/LIME 3.3〜3.5倍）が有効。音声単独切り出しには保持率・差分設計が別途必要</p>
<p class="slide-bridge">次へのつなぎ：「本研究で得られた知見の価値を整理します。」</p>
</div>

<div class="slide-card">
<div class="slide-card-top"><span class="slide-no">Slide 17 · 研究の貢献</span><span class="slide-time">約0:40</span></div>
<h4>本研究の意義：「説明としての良さ」と「音声加工としての良さ」のギャップの解明</h4>
<p class="slide-msg">①音響誤差（MAE）≠ 文字誤り率（CER）、②声・単語の位置説明力（SHAP・Occlusion）≠ 再構成適性（細密な絶対IG 97%）、③位置特定 ≠ 音声切り出しを実証。</p>
<p class="slide-vis"><strong>載せる図：</strong>3つの「イコールではない（≠）」を並べたビジュアルカード。単一指標だけで判断せず、4生成ASR×10手法・独立評価器 Reazon・全保持NNLS対照・同面積エネルギー／ランダム対照を置いて厳密に検証した点を強調。</p>
<p class="slide-bridge">次へのつなぎ：「これらを踏まえた今後の展望で発表を締めくくります。」</p>
</div>

<div class="slide-card">
<div class="slide-card-top"><span class="slide-no">Slide 18 · 今後の展望</span><span class="slide-time">約0:35</span></div>
<h4>残された課題と今後の展望</h4>
<p class="slide-msg">① 0か1かのハードマスクから連続重み（ソフトマスク・複素STFT重み付け）への拡張、② 細密化した摂動系マップと全文差分による単語音声抽出。</p>
<p class="slide-vis"><strong>載せる箇条書き＋小図：</strong><br>1. 音の連続性を壊さない「ソフトマスク（除外区画も完全な0にせず連続重みで減衰）」および複素スペクトル位相保持の検証<br>2. SHAP等の高い声・単語局在性とIGの細密な周波数解像度を両立するハイブリッドマスク（細密区画化や段階的絞り込み）の検討<br>3. 単語別マップと全文マップの差分による単語抽出と、手動境界確認・人間による聴取評価の実施、複数話者データへの拡張</p>
<p class="slide-bridge">結び：「以上で発表を終わります。ご清聴ありがとうございました。」</p>
</div>
</div>

<details>
<summary>質疑応答に備えて Appendix（補足スライド）に入れておく項目一覧</summary>
<div class="table-scroll">
<table>
<thead>
<tr>
<th>補足テーマ</th>
<th>想定される質問</th>
<th>用意しておく図表・数値（既存資料から転用可能）</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>F と IG の数式定義・基準入力</strong></td>
<td>「IGの基準（ベースライン）は何を使った？なぜ単純なゼロではないのか？」</td>
<td><code>seminar-20261125-v2</code> 8〜10頁の式と、無音特徴基準 vs 帯域中央値基準の比較結果（実験1：順位相関 0.645、CER差は近く結論不変）。</td>
</tr>
<tr>
<td><strong>数値品質（Completeness）と積分点数</strong></td>
<td>「64点積分で近似誤差は大丈夫だったのか？」</td>
<td>品質基準（絶対残差 ≤ 0.01 または相対 ≤ 10%）の説明と、64→128→256点へ引き上げた際の合格率推移、合格群のみに絞っても主結論（声優勢相関・摂動系集中順位）が一致した表。</td>
</tr>
<tr>
<td><strong>失敗・欠測・NNLS未収束・対照条件の扱い</strong></td>
<td>「認識失敗やスコア不一致のデータ、逆変換自体の影響はどう扱ったか？」</td>
<td>失敗を0や成功に置き換えず分離した方針（Phase 4 <code>confirm</code> 1,011/14,400・<code>observe</code> 582/40,000、Phase 5 641/1,860）と、全保持NNLS対照・同面積エネルギー／ランダム対照との同時比較表。</td>
</tr>
<tr>
<td><strong>モデル間の特性差</strong></td>
<td>「なぜ Whisper より LaboroTV の方が −5 dB で改善幅が大きかったのか？」</td>
<td>案②の確認データにおける clean→mixture 悪化幅の表（Whisper +16.1 pp に対し LaboroTV +61.0 pp、Reazon +38.9 pp）とモデル間のマスクJaccard（約0.56〜0.66）。</td>
</tr>
</tbody>
</table>
</div>
</details>

<div class="jump-banner">
<div>
<strong>直近（11月25日12:00以降）の各実験の詳細数値・個別グラフを見る</strong><br>
<span>実験1〜6それぞれの処理件数・信頼区間・保存プロットへのリンクはこちらにまとめています。</span>
</div>
<a class="jump-btn" href="summary-20261125.md">← 11/25以降の実験まとめへ戻る</a>
</div>
