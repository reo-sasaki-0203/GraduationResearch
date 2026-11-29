# 卒業研究の全体構成と発表スライド案：なぜ行い、何を測り、何が分かったか

<div class="jump-banner">
<div>
<strong>11月25日12:00以降の個別実験まとめと相互参照できます</strong><br>
<span>直近の完了5実験・進行中計算の詳細数値は、元のまとめページから確認できます。</span>
</div>
<a class="jump-btn" href="summary-20261125.md">← 11/25以降の実験まとめへ戻る</a>
</div>

<div class="meta-banner">
<p><strong>このページの位置づけ：</strong>2026年10月の主実験（1,000発話）から 2026年11月29日 21:42（日本時間・確認時点）までの保存済み実測と現在進行中の計算を踏まえ、<strong>① 卒業研究全体を一本の筋道として理解できるストーリー整理</strong> と、<strong>② 音声認識（ASR）や説明可能AI（XAI）に詳しくない聴衆に向けた研究発表スライド構成案</strong> をまとめたページです。（※スマートフォンからも全図表・実測グラフをそのまま閲覧・タップ拡大できます）</p>
<p><strong>記述の原則：</strong>研究目的と仮説の枠組みは本人の発表資料（<code>seminar-20261125-v2</code> 等）に基づき、全体の章立て・スライド配分は実測結果を踏まえた構成案として整理しています。未完了の実験や模式図・ダミー図は実測値と明確に区別しています。</p>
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
<strong><a href="#phase3">Phase 3：手法・モデル・雑音強度の切り分け</a></strong> <span class="st-badge st-done">完了</span><br>
①スコアを強く動かす遮蔽でも60%保持ではCER悪化（削りすぎの害）。②一方、<strong>強雑音（−5 dB）×旧世代ASR（LaboroTV）ではCERが −3.99 pp 改善</strong>する条件を発見！
</div>
</div>
<div class="roadmap-lane">
<h3>後半：最適設定での最終検証と単語抽出の解明（Phase 4〜5）</h3>
<div class="roadmap-step is-running">
<strong><a href="#phase4">Phase 4：10種XAIの最適保持率選定と横断本実験</a></strong> <span class="st-badge st-running">選定完了・本実験最終段階</span><br>
未使用10発話で「60%ではなく <strong>90〜97%保持（下位3〜10%のみ除去）</strong> が最良」と特定。採用設定での本実験は <code>confirm</code>・<code>old</code>・<code>new</code> まで完了し、最終 <code>observe</code> を計算中。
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
<div class="rich-plot-grid">
<figure class="rich-plot">
<a href="../../results/comparisons/deepfilternet3/main1000_20261010_dfn3_v1/figures/overall_audio_asr_metrics.png"></a>
<figcaption><strong>実測グラフ（1,000件4条件）：</strong>メルMAE・SI-SDRでは改善するのに平均CERが悪化する逆転（タップで原寸拡大）。</figcaption>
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
<span class="exp-meta">Phase 3（問いB：手法・モデル・雑音強度の切り分け） · 2026年11月25日 15:55 〜 11月28日 14:51完了 · 関連: <a href="advisor-followups.md">追試記録</a> / <a href="advisor-results.md">先行・追加3案</a></span>
<h2>Phase 3：寄与度手法の違い・複数ASR・雑音の強さ（SNR）による効果の切り分け <span class="st-badge st-done">完了</span></h2>
</div>

<div class="qa-block qa-why">
<span class="qa-label">① 私はなぜこの実験を行ったのか</span>
<p>Phase 2で「声の場所は選べている」と分かったため、次に確かめるべき疑問は2つありました。1つ目は<strong>「IG以外の重要度の測り方（区画を隠す遮蔽や勾配、別基準のIG）に変えれば再構成音は良くなるのか？」</strong>、2つ目は<strong>「Whisperは元から雑音に非常に強いため加工の恩恵が出にくく、もっと強い雑音（−5 dB）や雑音に弱い別世代のASRを生成側に使えば、実際に文字起こしが改善する場面があるのではないか？」</strong>という点です。</p>
</div>

<div class="qa-block qa-what">
<span class="qa-label">② 何を確かめるために何を測ったのか</span>
<div class="slide-flow">
<ol class="slide-steps">
<li><strong>スコアへの効き方 vs 再構成CER（案①・追加①）：</strong>重要と判定した区画を弱めたときの認識スコア変化（<strong>介入AUC</strong>）と、上位60%を残して音に戻したときの<strong>波形MAE・Reazon CER</strong>を4種類の生成ASR（Whisper / CSJ Transformer / CSJ Conformer / LaboroTV）で比較する。</li>
<li><strong>強雑音〜弱雑音×複数ASRの交差（案②・追加②）：</strong>確認85発話（追加②は60発話）に白色・交通雑音を <strong>−5 dB（雑音が声より強い）・0 dB・+10 dB</strong> で混ぜ、生成に関わらない独立評価器 Reazon 等の ΔCER を測る。</li>
<li><strong>同一区画のSNR追従（追加③）：</strong>新規30組で4段階にSNRを変え、同じ区画で声の割合が増えたときに重要度シェアも増えるかを比較する。</li>
</ol>
<div class="flow-chain" aria-label="Phase 3の多角的切り分けフロー図">
<div class="flow-node node-input">変える3つの軸：① XAI手法 ／ ② 生成ASR（4種） ／ ③ 雑音の強さ（−5, 0, +10 dB）</div>
<div class="flow-down">↓</div>
<div class="flow-node node-xai">介入AUC（説明としての効き方）と 再構成波形（音声加工としての性能）を分離測定</div>
<div class="flow-down">↓</div>
<div class="flow-node node-eval">独立評価器 Reazon の ΔCER（混合音より誤字が減る条件の実証）</div>
</div>
</div>
</div>

<div class="qa-block qa-result">
<span class="qa-label">③ 結果はどうだったか、どう読めばよいか</span>

<div class="slide-headline">
【結果】① スコアを最も強く動かす「遮蔽（介入AUC 0.628）」でも、上位60%だけ残す再構成では全モデルで波形MAEが下がる一方CERが大幅に悪化し、「60%保持は削りすぎ」と判明した。② 一方、雑音が非常に強い −5 dB 条件で LaboroTV 等のIGを使うと、独立評価器 Reazon の CER が混合音より平均 −3.99 ポイント（95%区間 −5.49〜−2.46 pp、白色雑音では −8.30 pp）明確に改善した。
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
<strong>🔍 どこに注目し、何を比較するか：</strong>左パネルの「全保持（30.0%）」が混合音（31.3%）より悪化していないことから、<strong>音を画像にして戻す逆変換自体は悪犯人ではなく、「40%もの面積を一気にゼロにする削りすぎ（60%保持）」が声を壊していた</strong>ことが分かります。そして右パネルから、<strong>雑音が声より強い過酷な条件（−5 dB、特に定常的な白色雑音）では、実際に第三者ASR（Reazon）の文字起こしを改善できる</strong>という本研究初の明確なプラス効果が得られました。
</div>
</div>

<div class="public-keep-media">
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
</div>
</div>
</section>

<section class="exp-card exp-running" id="phase4">
<div class="exp-head">
<span class="exp-meta">Phase 4（最適保持率の特定と最終横断実験） · 2026年11月28日開始 → 現在最終段階を計算中 · 関連: <a href="advisor-xai-tuned.md">設定選定と本実験</a></span>
<h2>Phase 4：10種類のXAI手法の最適保持率選定（完了）と、採用設定での本実験（最終段階を計算中） <span class="st-badge st-running">選定完了・observe計算中</span></h2>
</div>

<div class="qa-block qa-why">
<span class="qa-label">① 私はなぜこの実験を行ったのか</span>
<p>Phase 3で「上位60%保持は削りすぎだった」と分かったため、手法ごとの実力を公平に比べるには、まず<strong>「各手法で何%残せば一番文字誤りが少なくなるか」を本番とは別のデータで事前に決める</strong>必要がありました。あわせて比較対象を <strong>SHAP・LIME・SmoothGrad・Grad-CAM・Attention Rollout</strong> を含む計10種類のXAI手法へ広げ、選んだベスト設定で追加①〜③の本実験をやり直す総仕上げの検証を行いました。</p>
</div>

<div class="qa-block qa-what">
<span class="qa-label">② 何を確かめるために何を測ったのか（および 20:41 JST 時点の最新進捗）</span>
<p>未使用の開発用10発話×4モデル（共通有効37組、Grad-CAM 35組）で保持率 30%〜97% を総当たり評価して各手法の採用設定をロックしたのち、本実験の5段階キューを実行しています（11/29早朝の保存重複バグ修正・読戻し事前検証を経て、A100 GPU 4枚で継続実行中）。<strong>本日午前の時点（<code>confirm</code> 72/240組）から大きく進み、確認実験と混ぜ直し実験（<code>dev</code>・<code>confirm</code>・<code>old</code>・<code>new</code>）はすべて完了して最終の <code>observe</code> 段階に入っています。</strong></p>

<div class="stage-list" aria-label="Phase 4 最新進捗（2026-11-29 20:41 JST）">
<div class="stage-item">
<strong>1. <code>tune</code>（保持率選定）</strong>
<div class="stage-bar"><div class="stage-fill-done" style="width:100%"></div></div>
<span><strong>40 / 40 組 完了</strong></span>
</div>
<div class="stage-item">
<strong>2. <code>dev</code>（条件選定）</strong>
<div class="stage-bar"><div class="stage-fill-done" style="width:100%"></div></div>
<span><strong>48 / 48 組 完了</strong></span>
</div>
<div class="stage-item">
<strong>3. <code>confirm</code>（追加①・②確認）</strong>
<div class="stage-bar"><div class="stage-fill-done" style="width:100%"></div></div>
<span><strong>240 / 240 組 完了</strong>（1,440混合）</span>
</div>
<div class="stage-item">
<strong>4. <code>old</code>（旧5組×4SNR）</strong>
<div class="stage-bar"><div class="stage-fill-done" style="width:100%"></div></div>
<span><strong>20 / 20 組 完了</strong>（80混合）</span>
</div>
<div class="stage-item">
<strong>5. <code>new</code>（新30組×4SNR）</strong>
<div class="stage-bar"><div class="stage-fill-done" style="width:100%"></div></div>
<span><strong>120 / 120 組 完了</strong>（480混合）</span>
</div>
<div class="stage-item">
<strong>6. <code>observe</code>（既存1,000混合）</strong>
<div class="stage-bar"><div class="stage-fill-run" style="width:4.7%"></div></div>
<span><strong>188 / 4,000 組計算中</strong>（4.7%）</span>
</div>
</div>

<div class="public-keep-media">
<div class="rich-plot-grid">
<figure class="rich-plot">
<a href="../../results/analyses/advisor_xai/20261128_tuned_v2/figures/settings-ig.png"></a>
<figcaption><strong>選定完了グラフ（IG 2手法）：</strong>97%保持で平均CERが最小化（絶対IG 33.39%）。</figcaption>
</figure>
<figure class="rich-plot">
<a href="../../results/analyses/advisor_xai/20261128_tuned_v2/figures/settings-others.png"></a>
<figcaption><strong>選定完了グラフ（非IG 8手法）：</strong>全8手法で90%保持が平均CER最小となり採用。</figcaption>
</figure>
</div>
</div>
</div>

<div class="qa-block qa-result">
<span class="qa-label">③ 結果はどうだったか（選定完了分）、本実験完了後はどう読めばよいか</span>

<div class="slide-headline">
【選定の実測結果】全10手法すべてで「大きく削る（30〜60%）より、下位3〜10%だけを控えめに除く最大保持率（絶対IG 97%：CER 33.39%、正IG 97%：44.06%、他8手法 90%：37.81%〜50.08%）」が最も文字誤り率が低くなった（60%保持に比べ 20〜37 ポイント改善）。
</div>

<div class="fig-box is-dummy">
<div class="fig-top">
<span class="fig-title">模式図P4：最終段階 <code>observe</code> 完了・自動集計後に確認する「3つの判定ポイント」</span>
<span class="fig-tag tag-dummy">⚠️ 模式図・ダミー例示（本実験の最終集計値は未確定であり実測値ではありません）</span>
</div>
<div class="dummy-notice">
注意：<code>confirm</code>・<code>old</code>・<code>new</code> の個別計算は完了していますが、最終レポートは <code>observe</code> 完了（<code>COMPUTE_DONE</code>）後に一括検算・出力される設計です。下の数値は完成後の読み方を示す架空のダミー例です。
</div>
<div class="dual-panels">
<div class="chart-panel">
<h4>判定①：90%保持で絶対IG（97%）を上回る手法はあるか？</h4>
<p class="chart-sub">追加①（確認60発話）：各手法の Reazon CER − 絶対IG CER</p>
<div class="bar-row"><span class="bar-label">他手法が優位な例</span><div class="bar-track"><div class="bar-fill fill-dummy" style="width:32%"></div></div><span class="bar-val">例: −2.0 pp</span></div>
<div class="bar-row"><span class="bar-label">絶対IG 97%（基準）</span><div class="bar-track"><div class="bar-fill fill-ig" style="width:4%"></div></div><span class="bar-val">基準 0.0 pp</span></div>
<div class="bar-row"><span class="bar-label">絶対IGが優位な例</span><div class="bar-track"><div class="bar-fill fill-dummy" style="width:65%"></div></div><span class="bar-val">例: +6.5 pp</span></div>
</div>
<div class="chart-panel">
<h4>判定②：混合音に勝つ条件（ΔCER &lt; 0）と声への追従</h4>
<p class="chart-sub">追加②（360混合）と追加③（新30組の同一区画追従 ρ）</p>
<div class="bar-row"><span class="bar-label">−5 dB での改善幅</span><div class="bar-track"><div class="bar-fill fill-dummy" style="width:55%"></div></div><span class="bar-val">例: −4.2 pp</span></div>
<div class="bar-row"><span class="bar-label">0 / +10 dB の変化</span><div class="bar-track"><div class="bar-fill fill-dummy" style="width:22%"></div></div><span class="bar-val">例: −0.5 pp</span></div>
<div class="bar-row"><span class="bar-label">同一区画の追従 ρ</span><div class="bar-track"><div class="bar-fill fill-dummy" style="width:40%"></div></div><span class="bar-val">正か負か確認</span></div>
</div>
</div>
<div class="fig-guide">
<strong>🔍 完成後にどこに注目し、何を比較するか：</strong>① 10発話選定で好成績だった <strong>絶対IG（97%）</strong> や <strong>Attention Rollout・SmoothGrad・SHAP（90%）</strong> のどれが確認60発話でも最も誤字を抑えるか、② 控えめに削る90〜97%設定にしたことで、Phase 3では −5 dB だけだった「混合音に対する改善（ΔCER &lt; 0）」が 0 dB などにも広がるか、③ 新30組の同一区画追従（追加③）で SHAP・Occlusion 等が正の追従を示すかの3点を比較します（※DeepLIFT・LRPは伝播規則未検証のため未実施と明記します）。
</div>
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
<figcaption><strong>実測グラフ（Slide 14用メイン図）：</strong>10種類のXAI手法による発話区間への集中度分布（Occlusion・SHAP・LIMEが突出）。</figcaption>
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
<p class="slide-msg">答えは Yes。同面積の音量順やランダムより明確に「声」を優先して保持していた（保持差 J = +14.29 pp）。</p>
<p class="slide-vis"><strong>載せる図（図P2ベース）：</strong>混ぜる前の声・雑音パワーと照合した保持差 J の棒グラフ（IG +14.29 pp vs エネルギー +4.49 pp vs ランダム −0.04 pp）と実波形の減衰差。<strong>注目点：</strong>場所選び自体は成功していること。</p>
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

<div class="slide-card is-pending">
<div class="slide-card-top"><span class="slide-no">Slide 11 · 実験⑤（採用設定での本実験）</span><span class="slide-time">約0:55</span></div>
<h4>最適保持率（97% / 90%）での 4モデル × 10種XAI 横断比較（※最終集計差し込み枠）</h4>
<p class="slide-msg">【発表時差し込み】<code>observe</code> 完了後に確定する実測表を配置し、「絶対IG 97%に対する各手法の優劣」と「改善するSNR範囲」を示す。</p>
<p class="slide-vis"><strong>載せる図（現時点は模式図P4の枠組み）：</strong>左に確認60発話での10手法 CER・MAE 比較、右に追加②・③の条件別改善と追従相関。（※万一発表時点で一部計算中なら、完了済み段階と進行状況を明記して提示。）</p>
<p class="slide-bridge">次へのつなぎ：「ここまでを一度まとめ、もう1つの問いである『単語ごとの抽出』へ移ります。」</p>
</div>

<div class="slide-card">
<div class="slide-card-top"><span class="slide-no">Slide 12 · 小括①</span><span class="slide-time">約0:35</span></div>
<h4>前半のまとめ：発話全体の雑音除去について分かったこと</h4>
<p class="slide-msg">①重要領域は声を捉えている、②強く削ると連続性が壊れるため90〜97%保持が必要、③強雑音（−5 dB）で認識改善が成立する。</p>
<p class="slide-vis"><strong>載せる図（既存17頁のパイプライン図を改良）：</strong>パイプラインの各矢印に「◎ 声の選択は成功（J=+14.3pp）」「▲ 強すぎるハードマスクがボトルネック」「◎ −5 dB×LaboroTVでCER −3.99pp改善」と検証済みの結論ラベルを付けた整理図。</p>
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
<p class="slide-msg">素朴な仮説がそのまま通らない原因を1つずつ実験で切り分け、成立する条件と限界を明らかにした。</p>
<p class="slide-vis"><strong>載せる表：</strong><br>・<strong>問いA（声の場所）：</strong>◎ 声優勢領域を優先保持（J = +14.29 pp）<br>・<strong>問いB（雑音除去）：</strong>◯ 強雑音（−5 dB）×旧世代ASRでCER −3.99 pp改善。ただし強すぎるマスクは有害で90〜97%保持が必須<br>・<strong>問いC（単語抽出）：</strong>◯ 位置特定は摂動系（Occlusion/SHAP/LIME 3.3〜3.5倍）が有効。音声単独切り出しには保持率・差分設計が別途必要</p>
<p class="slide-bridge">次へのつなぎ：「本研究で得られた知見の価値を整理します。」</p>
</div>

<div class="slide-card">
<div class="slide-card-top"><span class="slide-no">Slide 17 · 研究の貢献</span><span class="slide-time">約0:40</span></div>
<h4>本研究の意義：「説明としての良さ」と「音声加工としての良さ」のギャップの解明</h4>
<p class="slide-msg">①音響誤差（MAE）と文字誤り率（CER）、②認識スコアへの効き方（AUC）と再構成品質、③位置特定と音声抽出の3つの違いを実証した。</p>
<p class="slide-vis"><strong>載せる図：</strong>3つの「イコールではない（≠）」を並べたビジュアルカード。単一指標だけで判断せず、独立評価器 Reazon・全保持対照・同面積エネルギー／ランダム対照を置いて厳密に検証した点を強調。</p>
<p class="slide-bridge">次へのつなぎ：「これらを踏まえた今後の展望で発表を締めくくります。」</p>
</div>

<div class="slide-card">
<div class="slide-card-top"><span class="slide-no">Slide 18 · 今後の展望</span><span class="slide-time">約0:35</span></div>
<h4>残された課題と今後の展望</h4>
<p class="slide-msg">① 0か1かのハードマスクから連続重み（ソフトマスク・複素STFT重み付け）への拡張、② 摂動系マップを用いた単語区間抽出と聴取評価。</p>
<p class="slide-vis"><strong>載せる箇条書き＋小図：</strong><br>1. 進行中の10手法本実験（<code>observe</code> 含む全段階）の最終比較確定<br>2. 音の連続性を壊さない「ソフトマスク（除外区画も完全な0にせず弱める）」の検証<br>3. 単語別マップと全文マップの差分による単語抽出と、手動境界・聴取評価の実施、複数話者データへの拡張</p>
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
<td><strong>失敗・欠測・NNLS未収束の扱い</strong></td>
<td>「認識失敗やスコア不一致のデータはどう扱ったか？」</td>
<td>失敗を0や成功に置き換えず分離した方針（例：単語区間XAIでの公式スコア照合差による630件除外、Grad-CAMゼロ質量11件、案②での無出力9件）。</td>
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
