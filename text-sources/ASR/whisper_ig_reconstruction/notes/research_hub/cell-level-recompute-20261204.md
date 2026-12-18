# 1メルセル単位XAI再計算まとめ（20261204_v1：2026年12月17日完了）

<div class="meta-banner">
  <span class="st-badge st-done">全ステージ完了・監査通過（2026-12-17 20:20 JST）</span>
  <span class="meta-item"><strong>Run ID：</strong><code>20261204_v1</code>（<code>results/analyses/cell_level_recompute/20261204_v1</code>）</span>
  <span class="meta-item"><strong>記録ポリシー：</strong>既存まとめ（<a href="summary-20261125.html">11月25日まとめ</a>）および旧97%履歴を非破壊で保全し、保存済み実測事実と考察（解釈・仮説）を明確に分離して記述しています。</span>
</div>

<div class="jump-banner">
  <a href="#sec1">1. 概要</a>
  <a href="#sec2">2. 動機と4つの変更点</a>
  <a href="#sec3">3. 11/25まとめとの対応表</a>
  <a href="#sec4">4. 再計算結果と図表（図1〜7）</a>
  <a href="#sec5">5. 旧実験との比較・4要因切り分け</a>
  <a href="#sec6">6. 考察・限界・卒論への示唆</a>
</div>

---

<a id="sec1"></a>
## 1. 概要（エグゼクティブサマリー）

### 実施の背景・期間・規模（保存済み実測）
本ページは、2026年12月4日から2026年12月17日 20:20:07 JST にかけて実施した **1メルセル単位（time-frequency 1-cell）での大規模XAI再計算（Run ID: `20261204_v1`）** の最終結果と、従来版（[11月25日12:00以降の実験まとめ](../../../../../ASR/whisper_ig_reconstruction/notes/research_hub/summary-20261125.html)）からの変化をまとめた統合レポートです。

<div class="exp-card">
  <h4>計算運用・完了状況（<code>progress_summary.json</code> / <code>provenance_audit.json</code>）</h4>
  <ul>
    <li><strong>対象実験：</strong>実験1〜実験6の全ステージ（対象条件に応じて「全面再計算」「条件付き下流再実行」「検証済み再利用」に分類）</li>
    <li><strong>2段階GPU運用：</strong>Phase A（<code>hercules</code> + <code>aurora</code> 並列8GPUで ESPnet 3モデル［CSJ-Transformer / CSJ-Conformer / LaboroTV］を先行実行・完了後に自動解放）→ Phase B（<code>hercules</code> Blackwell GPU 0/1 で Whisper を実行）</li>
    <li><strong>来歴監査（<code>audit_provenance.py</code>）：</strong>全 <strong>15,125</strong> DBタスクのうち、<code>recomputed = 15,045</code>、<code>reused = 80</code>、<code>stale_old_path_contamination = []</code>、<code>missing_output_files = []</code>、<code>missing_map_files = []</code>、<strong><code>clean = True</code></strong>。</li>
    <li><strong>10段階SNR制御検証（<code>controlled.json</code>）：</strong><code>exp2</code>（<code>old_snr10</code> 20件 + <code>new_snr10</code> 120件）および <code>exp6_ig90</code>（同20件 + 120件）の全 <strong>280ファイルすべてで <code>n_levels == 10</code>（100%）</strong> を確認。</li>
    <li><strong>本報告書の作成方針：</strong>GPUでの新規再計算は一切追加せず、完了済み公式出力のCPU集計・監査・可視化のみを行っています。</li>
  </ul>
</div>

<div class="table-scroll">
<table>
  <thead>
    <tr>
      <th>終了ステータス（<code>compute_status / verify_status</code>）</th>
      <th>件数</th>
      <th>割合</th>
      <th>内訳と扱い（0置き換えなし）</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>done / verified</code>（正常完了・検証済み）</td>
      <td><strong>15,022</strong></td>
      <td>99.32%</td>
      <td>新規再計算および再利用確認済みタスクの合計（<code>verified_tasks = 15,032</code> は下の <code>missing_target</code> 10件を含む）</td>
    </tr>
    <tr>
      <td><code>missing_target / verified</code>（正当な対象欠測）</td>
      <td><strong>10</strong></td>
      <td>0.07%</td>
      <td><code>laborotv</code> × <code>white_+0</code> の5発話（<code>BASIC5000_0519, 0761, 1507, 1801, 2655</code>）が混合音で空文字認識となったため、<code>exp2:confirm</code>（5件）と <code>exp6_ig90:confirm</code>（5件）で評価対象外</td>
    </tr>
    <tr>
      <td><code>skipped_by_shap_subset_policy</code>（方針による縮小スキップ）</td>
      <td><strong>31</strong></td>
      <td>0.20%</td>
      <td><code>exp3:tune</code> の40ペアのうち <code>shap_subset_plan.json</code>（1/5縮小→8ペア＋1補欠分）外の31件を計画どおり未実施（実験5・6でもDB登録外として層化抽出）</td>
    </tr>
    <tr>
      <td><code>unsupported_architecture</code> / <code>_2d</code> / <code>_cost_and_sdpa</code></td>
      <td><strong>60</strong></td>
      <td>0.40%</td>
      <td>すべて <code>exp3:tune</code>：<code>whisper/gradcam</code> 10件（2D周波数畳み込み層なし）、全4モデル <code>rollout</code> 40件（時間1Dアテンションのみ）、<code>whisper/rollout_perturb</code> 10件（SDPA非対応・eager約45分/発話）</td>
    </tr>
    <tr>
      <td><code>failed / failed</code>（計算失敗）</td>
      <td><strong>2</strong></td>
      <td>0.01%</td>
      <td><code>exp3:tune</code> の補助派生 <code>gradcam_energy_aux</code> で2件（<code>BASIC5000_1456 csj_conformer white_-5</code>、<code>BASIC5000_1873 laborotv white_+0</code>、理由：<code>Nonfinite or constant map</code>）</td>
    </tr>
    <tr>
      <td><strong>DB総タスク数（合計）</strong></td>
      <td><strong>15,125</strong></td>
      <td>100.0%</td>
      <td>欠測・失敗・非対応・スキップは集計分母から明示的に除外または件数併記し、0や成功に置換しない</td>
    </tr>
  </tbody>
</table>
</div>

### 結論として「何が変わったか／変わらなかったか」の要点

<div class="qa-block">
  <p><strong>大きく変わったこと（粒度統一・設定変更・バグ修正の影響）</strong></p>
  <ol>
    <li><strong>実験1-①・実験2・実験3・実験6で非IG系（特に勾配・摂動・Saliency系）の再構成性能が劇的に改善：</strong>旧来の粗い <code>8×10</code> タイルや <code>4×8</code> グループでは重要でない周囲セルを巻き込んで音質・CERが劣化していたが、1メルセル化したことで実験1-①（Whisper 60%保持）のIntervention AUCは <code>ig_median</code> が 0.566 → <strong>0.890</strong>、実験2の4モデル平均 Reazon CER は <code>ig_abs</code> が 56.87% → <strong>33.04%</strong>、<code>saliency</code> が 69.35% → <strong>34.33%</strong>、<code>occlusion</code> が 73.24% → <strong>35.66%</strong> へ大きく改善しました。</li>
    <li><strong>実験6（<code>exp6_ig90</code>）での優劣逆転：</strong>旧版では <code>ig_abs</code>（累積97%保持・面積制限緩い）が他手法に+5.6〜+16.6 pp勝っていたのに対し、IGを累積90%に揃えた <code>exp6_ig90</code> では <code>smoothgrad</code>（28.69%）、<code>saliency</code>（29.01%）、<code>rollout_energy_aux</code>（29.69%）、<code>occlusion</code>（30.40%）、<code>lime</code>（30.77%）が <code>ig_abs</code>（35.35%、実面積52.7%）より低い Reazon CER を達成しました。しかも <code>saliency</code>（<code>dev</code>選定 <code>laborotv/-5</code>）は混合音に対して <strong>-3.42 pp（99.5% CI: -5.96〜-0.71 pp）</strong> の統計的有意改善を示しました。</li>
    <li><strong>実験5（単語区間集中度）における摂動系とIG系の逆転：</strong>旧 <code>4×8</code> ブロックでは摂動系（<code>occlusion</code> 3.53×, <code>shap</code> 3.43×, <code>lime</code> 3.34×）が高い集中度を示していたが、1セル単位（<code>exp5_ig90</code>）では単一セル摂動の集中度が <strong>1.005〜1.020×（ほぼ一様）へ崩壊</strong>し、逆に <code>ig_pos</code>（<strong>1.797×</strong>）・<code>ig_abs</code>（<strong>1.787×</strong>）・<code>input_gradient</code>（<strong>1.763×</strong>）が優位に立ちました。また修正により Whisper の <code>bf16/float32</code> score check 失敗630件が <strong>148/148全合格</strong> へ解消しました。</li>
  </ol>
  <p><strong>変わらなかったこと（再計算でも維持された傾向・知見）</strong></p>
  <ol>
    <li><strong>高SNR帯でのIG（<code>ig_abs</code>）の単調整合性：</strong><code>new_snr10</code> 10段階検証（<code>-15 dB</code> 〜 <code>+30 dB</code>）において、雑音が減って音声比率が増すにつれ正の方向へ単調増加する傾向は <code>ig_abs</code>（<code>q_score</code>: +0.018 → +0.302、<code>gain_rho = +0.148</code>, <code>share_rho = +0.071</code>）で維持され、高SNR側で負へ落ち込む <code>occlusion</code>（+30 dBで -0.221）やエネルギー追従が強い <code>rollout_energy_aux</code>（<code>share_rho = -0.557</code>）との構造的違いが明確に残りました。</li>
    <li><strong>実験1-②（別表現STFT比較）の優位性：</strong>元々共通STFT 1ビン×1フレーム単位だったため再利用検証のみ行い、LaboroTV <code>-5 dB</code> での混合音比 ΔCER <strong>-3.99 pp</strong> は変更なく保持されました。</li>
    <li><strong>実験4・5における単語単独復元の困難さ：</strong>1セル化＋NNLS 100%収束達成後も、抽出単語区間単体の Reazon/Whisper による目標単語 CER は 1,225%〜1,799%台、完全一致 0件であり、発話文脈を切り離した短区間再構成だけで語彙一致させる課題は依然残っています。</li>
  </ol>
</div>

---

<a id="sec2"></a>
## 2. 再計算の動機と主な変更点

### なぜ再計算を行ったか
旧実験（2026年11月〜12月初旬の [11月25日まとめ](../../../../../ASR/whisper_ig_reconstruction/notes/research_hub/summary-20261125.html)）では、計算時間の制約から XAI マップの計算・集約・マスク単位が実験や手法ごとに異なっていました：
- 実験1-①（Whisper）・実験2・実験3では `8×10` タイル（またはモデル解像度のままの手法との混在）でマスク・評価を行っていました。
- 実験5・実験6の非IG手法（Occlusion / SHAP / LIME / 勾配系など）では `4×8` タイルや `1×8` 時間区画などの粗い集約ブロックを評価単位としていました。
- 実験3〜6で、IG系だけ累積寄与率 **97%** を基準にし、他手法は面積 **90%** を固定で用いるという選定ルールの非対称性が存在しました。

この結果、「手法間の差がアルゴリズム本質によるものか、ブロック粒度の粗さや保持率設定の違いによるものか」を厳密に切り分けられない課題がありました。本 Run `20261204_v1` はこの問題を一掃するために実行されました。

### 元の実験から変わった4つの要素

<div class="roadmap-grid">
  <div class="exp-card">
    <h4>① 計算・集約・マスク・評価の1メルセル統一（例外あり）</h4>
    <p>ESPnet 3モデル（<code>80 × T_m</code>）と Whisper（<code>128 × T_m</code>）の全手法について、寄与算出・マスク閾値適用・iSTFT/NNLS復元・評価をすべて <strong>1メルビン×1フレーム（1メルセル）</strong> に統一しました。</p>
    <p><strong>構造上非対応の例外：</strong></p>
    <ul>
      <li><code>gradcam</code>：2D周波数畳み込み層を持つ ESPnet 3モデルのみ対応。Whisper は最初の畳み込み <code>conv1</code> が128メル帯域をチャネル次元へ畳み込む構造のため <code>unsupported_architecture</code>（補助派生 <code>gradcam_energy_aux</code> を別枠評価）。</li>
      <li><code>rollout</code>：4モデルすべてアテンションが時間方向1Dのため2Dマップ本体は <code>unsupported_architecture_2d</code>。代替として <code>rollout_energy_aux</code>（実験3/6）と <code>rollout_perturb</code>（実験3はESPnetのみ試行、WhisperはSDPA非対応かつeager約45分/発話のため <code>unsupported_cost_and_sdpa</code>）を分離記録。</li>
    </ul>
  </div>
  <div class="exp-card">
    <h4>② 実験3〜6の IG 保持率を「累積90%」へ統一</h4>
    <p>旧版では実験3で選ばれた <strong>累積97%</strong> を実験4〜6でも使っていましたが、他手法（面積90%選択）と条件を近づけるため、実験3で候補上限を90%とした再選定（<code>settings_ig90.json</code>）を実施し、実験4・5・6の下流評価を <code>exp4_ig90</code> / <code>exp5_ig90</code> / <code>exp6_ig90</code> として新規生成しました。</p>
    <p>旧97%履歴（<code>exp3/settings.json</code>, <code>exp4/reuse_audit.json</code>）は上書きせずそのまま保全しています。なお「累積寄与90%」は正負・分布偏りの影響で<strong>実保持面積が常に90%になるとは限らない</strong>点（実測では実験6 <code>ig_abs</code> = <strong>52.7%</strong>、<code>ig_pos</code> = <strong>25.1%</strong>）に注意が必要です。</p>
  </div>
  <div class="exp-card">
    <h4>③ SHAP の段階的縮小（<code>shap_subset_plan.json</code>）</h4>
    <p>1メルセル単位で摂動型 Shapley 値（Permutation SHAP）を全発話へ適用すると計算時間が非現実的になるため、あらかじめ定義した層化抽出ルールに基づき、モデル×ステージ規模に応じた <strong>1/3〜1/50 の部分集合（8ペア＝16順列）</strong> へ計画的に縮小しました。</p>
    <ul>
      <li><strong>抽出比率ルール：</strong>12〜29件→1/3、30〜39件→1/4、40〜79件→1/5、80〜119件→1/8、120〜179件→1/12、180〜269件→1/18、270〜499件→1/27、500件以上→1/50。</li>
      <li><strong>各ステージ実施件数：</strong><code>exp3</code> 8/40、<code>exp5</code> 10/148（うち計画4対象＋補欠含め完了10・残り138 skipped）、<code>exp6:dev</code> 12/288、<code>exp6:old_snr10</code> 12/200、<code>exp6:confirm</code> 28/1,440、<code>exp6:new_snr10</code> 24/1,200、<code>exp6:observe</code> 80/4,000。</li>
    </ul>
  </div>
  <div class="exp-card">
    <h4>④ 実装・数値品質の修正（<code>bf16/float32</code>・NNLS監査）</h4>
    <ul>
      <li><strong>Whisper 特徴量精度一致修正：</strong>旧実験5（Whisper）ではモデル推論側（<code>bf16</code>）とスコア検証側（<code>float32</code>）の不一致等により630件の score mismatch 失敗が出ていましたが、本再計算で計算パスを整合させた結果、実験5 Whisper は <strong>148/148単位すべて score check 合格（失敗0件）</strong> へ改善しました。</li>
      <li><strong>NNLS 復元収束追跡：</strong>メル強度マスクからSTFT振幅へ戻す非負最小二乗法（NNLS）の収束状態を全ケース保存し、品質評価と分離して報告しています（実験4 <code>148/148</code> 収束、実験5 <code>148/148</code> 収束、実験6 <code>observe</code> <code>63,016/63,080</code> 収束）。</li>
    </ul>
  </div>
</div>

---

<a id="sec3"></a>
## 3. 『11月25日12:00以降の実験まとめ（全6実験完了）』との対応表

旧統合まとめ（[summary-20261125.md](../../../../../ASR/whisper_ig_reconstruction/notes/research_hub/summary-20261125.html)）の各実験と、今回の `20261204_v1` の関係を一覧に整理します。**全面再計算**・**条件付き下流再実行**・**再利用**の区分と分母・保存先を正確に確認できます。

<div class="table-scroll">
<table>
  <thead>
    <tr>
      <th>実験・サブ実験</th>
      <th>区分</th>
      <th>旧条件（11/25まとめ）</th>
      <th>新条件（<code>20261204_v1</code>）</th>
      <th>対象件数・分母</th>
      <th>旧参照 / 新保存先</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>実験1-①</strong><br>（Whisper XAI種・ベースライン比較）</td>
      <td><span class="st-badge st-done">全面再計算</span></td>
      <td><code>8×10</code> タイル集約（60%保持）</td>
      <td><strong>1メルセル</strong>（128×T_m、60%保持）</td>
      <td><code>dev</code> 12発話（72条件）、<code>confirm</code> 60発話（旧59とペア照合）</td>
      <td><a href="summary-20261125.html#exp1">旧#exp1</a> / <code>exp1/</code></td>
    </tr>
    <tr>
      <td><strong>実験1-②</strong><br>（別表現 STFT 128点 IG比較）</td>
      <td><span class="st-badge st-ended">再利用</span></td>
      <td>共通STFT 1ビン×1フレーム（<code>201×T_v</code>）</td>
      <td><strong>変更なし（すでに1セル）</strong></td>
      <td><code>dev</code> 72条件、<code>confirm</code> 510条件（実出力 csj_t 510 / csj_c 509 / laborotv 502 / whisper 510）</td>
      <td><a href="summary-20261125.html#exp1">旧#exp1</a> / <code>exp1/exp1b_reuse_audit.json</code></td>
    </tr>
    <tr>
      <td><strong>実験2（本実験）</strong><br>（4モデル固定60%・10段階SNR）</td>
      <td><span class="st-badge st-done">全面再計算</span></td>
      <td><code>8×10</code> タイル集約（60%保持）</td>
      <td><strong>1メルセル</strong>（60%保持、10段階SNR <code>controlled.json</code>含む）</td>
      <td><code>dev</code> 288、<code>confirm</code> 1,435（+<code>missing_target</code> 5）、<code>old_snr10</code> 200、<code>new_snr10</code> 1,200、<code>observe</code> 4,000、<code>bridge</code> 48</td>
      <td><a href="summary-20261125.html#exp2">旧#exp2</a> / <code>exp2/</code></td>
    </tr>
    <tr>
      <td><strong>実験2-副系95%</strong><br>（副系サブセット比較）</td>
      <td><span class="st-badge st-ended">再利用</span></td>
      <td>共通設定95%補助評価</td>
      <td><strong>変更なし（監査で検証済み再利用）</strong></td>
      <td>監査対象3ユニット（<code>reuse_mode=reused</code>）</td>
      <td><a href="summary-20261125.html#exp2">旧#exp2</a> / <code>exp2/exp2_sub95_reuse_audit.json</code></td>
    </tr>
    <tr>
      <td><strong>実験3</strong><br>（10手法以上の保持率選定）</td>
      <td><span class="st-badge st-done">全面再計算</span><br>＋上限90%再選定</td>
      <td><code>4×8</code>（Whisper）/ <code>8×10</code>（ESPnet）＋ IG 97%選</td>
      <td><strong>1メルセル</strong>＋<code>settings_ig90.json</code>（IG上限<strong>90%</strong>、97%履歴も<code>settings.json</code>へ別保存）</td>
      <td><code>tune</code> 10発話×4モデル=40ペア（<code>shap</code> 8/40・<code>rollout</code> 全40非対応・<code>whisper/gradcam</code> 10非対応・<code>gradcam_energy_aux</code> 2失敗）</td>
      <td><a href="summary-20261125.html#exp3">旧#exp3</a> / <code>exp3/settings_ig90.json</code></td>
    </tr>
    <tr>
      <td><strong>実験4</strong><br>（Whisper 1セル IG 単語局在）</td>
      <td><span class="st-badge st-running">条件付き下流再実行</span><br>（97%元は再利用）</td>
      <td>1メルセル IGマップ＋<strong>97%</strong>保持マスク（NNLS未収束44/148）</td>
      <td>既存97%元を<code>reuse_audit.json</code>で保全しつつ、下流の<strong>90%マスク評価</strong>を<code>exp4_ig90</code>で再計算（NNLS 148/148収束）</td>
      <td>10発話・148単語単位（区間評価 <code>bounds_n=134</code>、認識評価 <code>cer_n=147</code>）</td>
      <td><a href="summary-20261125.html#exp4">旧#exp4</a> / <code>exp4/reuse_audit.json</code>, <code>exp4_ig90/</code></td>
    </tr>
    <tr>
      <td><strong>実験5</strong><br>（Whisper 単語XAI比較＋4モデル横並び）</td>
      <td><span class="st-badge st-done">全面再計算</span></td>
      <td><code>4×8</code>ブロック（SHAP/Occ/LIME優位）＋Whisper score mismatch 630件</td>
      <td><strong>1メルセル</strong>＋<strong>IG 90%</strong>＋<code>bf16/float32</code>修正（SHAPは層化抽出10/148）＋共通<code>sample_0002</code> 4モデル比較</td>
      <td>148単語単位（全非SHAP/非構造例外手法で score check 148/148合格、<code>loc_n=134</code>、SHAP <code>10/148</code>［<code>loc_n=9</code>］、<code>gradcam</code>/<code>rollout</code> 148非対応）</td>
      <td><a href="summary-20261125.html#exp5">旧#exp5</a> / <code>exp5_ig90/</code></td>
    </tr>
    <tr>
      <td><strong>実験6</strong><br>（選定保持率での横断比較・Addition①②・10段階SNR）</td>
      <td><span class="st-badge st-done">全面再計算</span></td>
      <td>手法別ブロック混在＋IG 97%選</td>
      <td><strong>1メルセル</strong>＋<strong>IG 90%統一（<code>exp6_ig90</code>）</strong>＋SHAP 1/18〜1/50縮小＋<code>rollout_energy_aux</code> / <code>gradcam_energy_aux</code>追加</td>
      <td><code>dev</code> 288、<code>confirm</code> 1,435（+<code>missing_target</code> 5）、<code>old_snr10</code> 200、<code>new_snr10</code> 1,200、<code>observe</code> 4,000（SHAP計156ケース）</td>
      <td><a href="summary-20261125.html#exp6">旧#exp6</a> / <code>exp6_ig90/</code></td>
    </tr>
  </tbody>
</table>
</div>

---

<a id="sec4"></a>
## 4. 再計算結果のまとめとグラフ・図

本節では、主要な評価指標の読み方を短く整理した上で、`20261204_v1` の公式集計から作成した **7枚の比較グラフ** と実測表を示します。

<div class="glossary-grid">
  <div class="glossary-item">
    <strong>Intervention AUC（介入AUC）</strong>
    寄与度上位 10% / 20% / 30% のセルをマスクした時の劣化/変化曲線下面積。高いほど「モデルが本当に依存する時間周波数領域」を当てていることを表します。
  </div>
  <div class="glossary-item">
    <strong>Reazon CER（%） / ΔCER（pp）</strong>
    再構成音声を外部ASR（ReazonSpeech）へ通した際の文字誤り率。ΔCER は混合音や基準音に対する差分（パーセントポイント `pp`）で、<strong>負（または小さい値）ほど良好</strong>です。
  </div>
  <div class="glossary-item">
    <strong>J（pp）</strong>
    XAI上位セルで再構成した音声の ΔCER に対し、エネルギー基準やランダム基準と比較して「どれだけ意味のある選択になっているか」を測る優位度指標（大きいほど良い）。
  </div>
  <div class="glossary-item">
    <strong>ΔSI-SDR（dB）</strong>
    元のクリーン音に対するスケール不変信号対歪み比の改善量。<strong>正で大きいほど音響的な雑音抑圧・波形忠実度が高い</strong>ことを示します。
  </div>
  <div class="glossary-item">
    <strong>$q_{\text{score}}$・$\rho_{\text{share}} / \rho_{\text{gain}}$</strong>
    $q_{\text{score}}$ は雑音セル対音声セルへの選択偏り指標（正＝クリーン音声側を優先選択）。10段階SNRでは真の音声比変化と追跡値の相関（スピアマン $\rho_{\text{share}}, \rho_{\text{gain}}$）を見ます。
  </div>
  <div class="glossary-item">
    <strong>単語区間集中度（concentration）</strong>
    発話全体における対象単語の再生時間割合に対し、XAI寄与度質量（mass）が何倍その単語区間に集中しているか（$> 1.0\times$ なら単語区間に集中、$= 1.0\times$ は一様で局在なし）。
  </div>
</div>

### 図1：実験1-①（Whisper 60%保持）の旧8×10タイル vs 新1メルセル比較
<figure class="fig-box rich-plot">
  
  <figcaption class="fig-cap">図1：実験1-①（<code>confirm</code>：新 n=60 vs 旧 n=59）における Intervention AUC（左）、Reazon ΔCER（中）、優位指標 J および 1発話あたり計算時間中央値（右）。1セル化により全手法で介入AUCが急上昇し、60%保持再構成のΔCER劣化幅が旧版（+16.7〜+45.9 pp）からほぼ混合音水準（-1.28〜+7.92 pp）まで縮小した一方、1発話計算時間は約18倍（129.5秒 → 2,319.8秒）に増加しています。</figcaption>
</figure>

### 図2：実験3（10手法＋補助派生の保持率選定・旧条件 vs 新1セル90%）
<figure class="fig-box rich-plot">
  
  <figcaption class="fig-cap">図2：左図は <code>ig_abs</code>・<code>ig_pos</code> の保持率別 Reazon CER 推移（90%以下上限 <code>settings_ig90.json</code> と、旧97%履歴 <code>settings.json</code> を併記）。右図は <code>chosen=90%</code> 到達時の手法別 CER（旧タイル vs 新1セル）。1セル化により <code>lime_zero</code>（28.69%）・<code>lime</code>（30.38%）・<code>smoothgrad</code>（31.10%）・<code>saliency</code>（31.23%）が大きく低下し、逆に <code>shap</code> は縮小抽出 n=9 の影響で 63.83% と不安定になりました。<code>gradcam_energy_aux</code> は40ペア中2件が非有限マップで失敗し n=38 です。</figcaption>
</figure>

### 図3：実験2（4モデル固定60%・10段階SNR制御検証）
<figure class="fig-box rich-plot">
  
  <figcaption class="fig-cap">図3：実験2 <code>confirm</code>（割り当て4モデル平均、n=238ケース［LaboroTV欠測2件除く］）における Reazon CER・ΔSI-SDR・J（上段）と、10段階SNR <code>new_snr10</code>（下段：<code>controlled.json</code> 120件）の音声比変化追従相関 <code>share_rho / gain_rho</code>。旧8×10で高止まりしていた Reazon CER（51〜79%）が1セル化で <code>ig_median_abs</code> 31.69%（J=26.52 pp）・<code>ig_abs</code> 33.04%（ΔSI-SDR +0.53 dB）へと大幅に改善しました。ただし <code>input_gradient</code>（63.43%）はESPnet側（約80%）での劣化が強く残っています。</figcaption>
</figure>

### 図4：実験6 <code>confirm</code>（90%統合条件・Addition ①／②の99.5%信頼区間）
<figure class="fig-box rich-plot">
  
  <figcaption class="fig-cap">図4：実験6（<code>exp6_ig90</code>）<code>confirm</code> の4モデル平均 Reazon CER（左）と Bonferroni 補正 99.5% 信頼区間（中：Addition ① 対 <code>ig_abs 90%</code> 差分 n=58［SHAPのみ n=6］、右：Addition ② <code>dev</code> 最良設定の対混合音差分 n=60［<code>gradcam_energy_aux</code> n=55, <code>shap</code> は <code>dev_n=0</code> でスキップ］）。右側で <code>saliency</code>（<code>laborotv/-5</code> 選定）が混合音に対して <strong>-3.42 pp（99.5% CI: -5.96〜-0.71 pp）</strong> と0を跨がない統計的有意改善を達成しました。</figcaption>
</figure>

### 図5：実験6 10段階SNR <code>q_score</code> 推移と <code>observe</code> 4,000ケース比較
<figure class="fig-box rich-plot">
  
  <figcaption class="fig-cap">図5：左図は <code>new_snr10</code>（10段階SNR：-15 dB 〜 +30 dB、n=1,200）における4モデル平均 <code>q_score</code> 推移。<code>ig_abs</code>（+0.018 → +0.302）が全SNR帯で単調増加するのに対し、<code>occlusion</code> や <code>lime</code> は +30 dB 側で負転（音声セルより雑音/無音セルを相対的に多く拾う逆転現象）します。右図は <code>observe</code>（4,000ケース）の旧4×8/8×10版 vs 新1セル版の <code>q_score</code> 比較で、旧版首位だった <code>shap</code>（0.681 → 0.158、n=80）と <code>lime</code>（0.544 → 0.028）が大きく下がり、<code>rollout_energy_aux</code>（0.402）や <code>ig_abs</code>（0.239）が上位に残りました。</figcaption>
</figure>

### 図6：実験4・実験5（単語区間集中度・目標単語CER・NNLS収束）
<figure class="fig-box rich-plot">
  
  <figcaption class="fig-cap">図6：実験4・5（148単語単位、区間評価 n=134）の実測比較。左図のとおり Whisper では旧 <code>4×8</code> で高かった摂動系（3.34〜3.53×）が 1セル化（<code>exp5_ig90</code>）で <strong>1.005〜1.020×</strong> へ落ち、勾配/IG系が <strong>1.584〜1.797×</strong>（<code>ig_abs</code> の区間内外保持率差 +7.74 pp）で上回りました。中図の共通発話 <code>sample_0002</code> 4モデル横並びでは ESPnet 3モデルが Occlusion でも 2.47〜2.53× を保つ一方 Whisper のみ 1.01× に留まるモデル構造差が見られます。右図では NNLS 収束が旧44件未収束→全件収束へ改善した一方、目標単語CERは依然 1,225〜1,799%台（完全一致 0/147）です。</figcaption>
</figure>

### 図7：計算コスト（GPU時間・発話あたり中央値）と全タスク完走・品質内訳
<figure class="fig-box rich-plot">
  
  <figcaption class="fig-cap">図7：<code>exp2 + exp6_ig90</code> のモデル別総計算時間（左）と1ケース中央値時間（中）、および全15,125タスクのステータス・IG数値品質合格率・NNLS収束率（右）。ESPnet 3モデルが各合計 129〜137 GPU時間（中央値 55〜94秒）で完了するのに対し、Whisper 単体は <strong>1,666.7 GPU時間</strong>（exp2 829.6h + exp6 837.1h、中央値 約1,004〜1,164秒）を要し、総計算資源の約8割を占めました。また <code>exp6_ig90</code> の Whisper における IG 数値品質（積分完全性）合格率は <code>confirm</code> 335/360（93.1%）・<code>new_snr10</code> 249/300（83.0%）で、ESPnet（96.7〜100%）よりやや低い点も記録されています。</figcaption>
</figure>

---

<a id="sec5"></a>
## 5. 元の実験結果との比較（何が変わったか・変わらなかったか）

各実験の「旧実測 vs 新実測」を数値で突き合わせ、差が生じた理由を **① 1セル化（粒度変更）、② IG保持率 97%→90%（設定変更）、③ SHAP縮小（標本数・分母の差）、④ 実装修正（精度・収束改善）** の4要因へ切り分けて示します。また、**処理完了・IG数値品質・音響指標・認識精度（CER）** は互いに独立した評価軸として分けて記します。

### 5.1 実験1-①・実験2 の旧 vs 新比較

<div class="table-scroll">
<table>
  <thead>
    <tr>
      <th>実験 / 手法</th>
      <th>旧 数値（8×10タイル）</th>
      <th>新 数値（1メルセル）</th>
      <th>主な差分と4要因の切り分け</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>実験1-① <code>ig_median</code></strong>（Whisper 60%）</td>
      <td>AUC 0.566 / ΔCER<sub>Reazon</sub> +22.13 pp / J 33.10 / 129.5s</td>
      <td>AUC <strong>0.890</strong> / ΔCER<sub>Reazon</sub> <strong>+1.16 pp</strong> / J 31.33 / 2,319.8s</td>
      <td><strong>①1セル化</strong>：重要セルのみを精密保持でき AUC・ΔCER が劇的改善（Jは維持）。完了 60/60、IG品質 53/60、NNLS 52/60、計算時間約18倍</td>
    </tr>
    <tr>
      <td><strong>実験1-① <code>ig_silence</code></strong>（Whisper 60%）</td>
      <td>AUC 0.491 / ΔCER<sub>Reazon</sub> +23.69 pp / J 21.19</td>
      <td>AUC <strong>0.747</strong> / ΔCER<sub>Reazon</sub> <strong>+4.33 pp</strong> / J 20.32</td>
      <td><strong>①1セル化</strong>：AUC +0.256・ΔCER -19.36 pp改善。IG品質合格 42/60（<code>ig_median</code> の53/60より不安定）</td>
    </tr>
    <tr>
      <td><strong>実験1-① <code>occlusion</code></strong>（Whisper 60%）</td>
      <td>AUC 0.628 / ΔCER<sub>Reazon</sub> +30.87 pp / J 23.31</td>
      <td>AUC <strong>0.747</strong> / ΔCER<sub>Reazon</sub> <strong>-1.28 pp</strong> / J 26.54</td>
      <td><strong>①1セル化</strong>：60%保持の認識劣化が消失（95% CI -3.39〜+0.69 pp）。NNLS 51/60</td>
    </tr>
    <tr>
      <td><strong>実験2 <code>ig_abs</code></strong>（4モデル平均 60%）</td>
      <td>CER 56.87%</td>
      <td>CER <strong>33.04%</strong>（ΔSI-SDR +0.53 dB, J 18.06 pp）</td>
      <td><strong>①1セル化</strong>：旧タイルで残っていた56%台から混合音（約31.15%）近傍へ改善。NNLS 225/238</td>
    </tr>
    <tr>
      <td><strong>実験2 <code>ig_median_abs</code></strong>（新追加, 60%）</td>
      <td>（旧4モデル平均には未集計）</td>
      <td>CER <strong>31.69%</strong>（ΔSI-SDR +1.08 dB, J 26.52 pp）</td>
      <td><strong>①1セル化＋基準線変更</strong>：基準音を無音→中央値へ変えることで <code>ig_abs</code> より高い音響品質（+1.08 dB）と J（26.52 pp）</td>
    </tr>
    <tr>
      <td><strong>実験2 <code>saliency</code> / <code>occlusion</code></strong></td>
      <td>CER 69.35% / 73.24%</td>
      <td>CER <strong>34.33%</strong> / <strong>35.66%</strong></td>
      <td><strong>①1セル化</strong>：-35 pp超の改善。ただし <code>input_gradient</code> のみ ESPnet 側で <strong>63.43%</strong>（旧79.38%）と依然劣化大</td>
    </tr>
  </tbody>
</table>
</div>

### 5.2 実験3・実験6（90%統一）の旧 vs 新比較

<div class="table-scroll">
<table>
  <thead>
    <tr>
      <th>実験 / 手法</th>
      <th>旧 数値（タイル混在＋IG 97%）</th>
      <th>新 数値（1メルセル＋IG 90%）</th>
      <th>主な差分と4要因の切り分け</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>実験3 <code>ig_abs</code> / <code>ig_pos</code></strong>（40ペア）</td>
      <td>97%選択: 33.39% / 44.06%</td>
      <td><strong>90%上限選</strong>: <strong>40.52%</strong> / <strong>49.01%</strong><br>（参考：1セル97%履歴では 33.54% / 45.74%）</td>
      <td><strong>②97%→90%変更</strong>：同じ1セルでも97%時の CER（33.54%）は旧とほぼ同じであり、40.52%への増加は<strong>上限90%化そのもの</strong>が主因</td>
    </tr>
    <tr>
      <td><strong>実験3 <code>lime</code> / <code>smoothgrad</code> / <code>saliency</code></strong></td>
      <td>90%面積: 43.52% / 42.26% / 43.42%</td>
      <td>90%面積: <strong>30.38%</strong> / <strong>31.10%</strong> / <strong>31.23%</strong><br>（<code>lime_zero</code>: <strong>28.69%</strong>）</td>
      <td><strong>①1セル化</strong>：面積同じ90%のまま細粒度化しただけで CER が -11〜-13 pp 低下（有効セルの取りこぼし減少）</td>
    </tr>
    <tr>
      <td><strong>実験3 <code>shap</code></strong>（<code>tune</code>）</td>
      <td>90%面積: 42.63%</td>
      <td>90%面積: <strong>63.83%</strong>（<code>valid=9/9</code>, skipped 31）</td>
      <td><strong>③SHAP縮小＋①1セル化</strong>：1/5層化抽出（n=9）かつ1セル16順列の分散増大により大きく悪化。全量と直接同列比較不可</td>
    </tr>
    <tr>
      <td><strong>実験6 <code>ig_abs</code></strong>（<code>confirm</code> 4モデル平均）</td>
      <td>CER <strong>29.43%</strong>（ΔSI-SDR +0.55 dB）</td>
      <td>CER <strong>35.35%</strong>（実面積 <strong>52.7%</strong>, ΔSI-SDR +0.48 dB, J 21.48）</td>
      <td><strong>②97%→90%変更</strong>：累積寄与率90%の閾値で打ち切ると実際の時間周波数保持面積が52.7%まで減るため、CERが+5.92 pp上昇</td>
    </tr>
    <tr>
      <td><strong>実験6 <code>smoothgrad</code> / <code>saliency</code> / <code>occlusion</code> / <code>lime</code></strong></td>
      <td>CER 39.42% / 39.20% / 39.94% / 38.13%</td>
      <td>CER <strong>28.69%</strong> / <strong>29.01%</strong> / <strong>30.40%</strong> / <strong>30.77%</strong>（実面積 90.0%）</td>
      <td><strong>①1セル化＋②面積対比</strong>：1セル化で音質・CERが大幅改善したうえ、保持面積が90.0%と広いため <code>ig_abs 90%</code>（実面積52.7%）を -4.7〜-6.7 pp 下回った</td>
    </tr>
    <tr>
      <td><strong>実験6 <code>shap</code></strong>（<code>confirm</code>）</td>
      <td>CER 37.25% / <code>observe q</code> 0.681（n=3,946）</td>
      <td>CER 34.16%（n=6のみ有意対比）/ <code>observe q</code> <strong>0.158</strong>（n=80）</td>
      <td><strong>③SHAP縮小＋①1セル化</strong>：標本数が約1/50に減ったうえ、1セル摂動の信号変化が小さく <code>observe q_score</code> も大幅に低下</td>
    </tr>
    <tr>
      <td><strong>実験6 <code>rollout</code> → <code>rollout_energy_aux</code></strong></td>
      <td>CER 35.51% / <code>observe q</code> 0.345</td>
      <td>CER <strong>29.69%</strong> / <code>observe q</code> <strong>0.402</strong> / <code>share_rho=-0.557</code></td>
      <td><strong>①補助派生仕様</strong>：エネルギー重み付けにより高SNR側での <code>q_score</code> は +0.798 と高いが <code>share_rho</code> が強い負（エネルギー依存）</td>
    </tr>
  </tbody>
</table>
</div>

### 5.3 実験4・実験5（Whisper 単語区間局在・148単位）の旧 vs 新比較

<div class="table-scroll">
<table>
  <thead>
    <tr>
      <th>実験 / 手法</th>
      <th>旧 数値（実験4: 97% / 実験5: 4×8＋bug）</th>
      <th>新 数値（<code>exp4_ig90</code> / <code>exp5_ig90</code> 1セル90%）</th>
      <th>主な差分と4要因の切り分け</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>実験4 <code>ig_abs</code></strong>（148単位, loc_n=134）</td>
      <td>集中度 <strong>1.808×</strong> / 内外保持 83.40% vs 79.44%（差 +3.95 pp）<br>NNLS未収束 <strong>44/148</strong> / 単語CER 1,791.27%</td>
      <td>集中度 <strong>1.785×</strong>（中央値1.500） / 内外 77.26% vs 69.44%（差 <strong>+7.82 pp</strong>）<br>NNLS収束 <strong>148/148</strong> / 単語CER 1,633.84%</td>
      <td><strong>②97%→90%＋④NNLS収束確認</strong>：90%下流再計算により内外保持の分離幅が約2倍（+3.95→+7.82 pp）に明確化し、NNLSも100%収束</td>
    </tr>
    <tr>
      <td><strong>実験5 <code>occlusion</code> / <code>lime</code></strong>（Whisper）</td>
      <td>集中度 <strong>3.525×</strong> / <strong>3.340×</strong>（4×8, valid=83, score fail 多数）</td>
      <td>集中度 <strong>1.005×</strong> / <strong>1.014×</strong>（1セル, <strong>合格148/148</strong>, loc_n=134）</td>
      <td><strong>①1セル化＋④bf16一致修正</strong>：旧630件の score mismatch は完全解消。一方で摂動を1メルセルにすると音素・単語破壊が起きにくく集中度が約1.0×へ崩壊</td>
    </tr>
    <tr>
      <td><strong>実験5 <code>shap</code></strong>（Whisper）</td>
      <td>集中度 <strong>3.428×</strong>（4×8, valid=83）</td>
      <td>集中度 <strong>1.080×</strong>（1セル, <code>loc_n=9</code>, 138件 skipped）</td>
      <td><strong>①1セル化＋③SHAP縮小</strong>：標本数10単位（区間9件）のみでも、1セル摂動の集中度低下傾向は <code>occlusion/lime</code> と一貫</td>
    </tr>
    <tr>
      <td><strong>実験5 <code>ig_abs</code> / <code>ig_pos</code></strong>（Whisper）</td>
      <td>集中度 <strong>1.357×</strong> / <strong>1.364×</strong>（97%, valid=83）</td>
      <td>集中度 <strong>1.787×</strong> / <strong>1.797×</strong>（90%, <strong>合格148/148</strong>）</td>
      <td><strong>②90%集中＋④精度一致修正</strong>：旧版の score mismatch 除外を解消して全148単位へ拡張された結果、IG系の単語集中度はむしろ大きく上昇</td>
    </tr>
    <tr>
      <td><strong>実験5 <code>input_gradient</code> / <code>smoothgrad</code> / <code>saliency</code></strong></td>
      <td>集中度 1.486× / 1.398× / 1.371×</td>
      <td>集中度 <strong>1.763×</strong> / <strong>1.633×</strong> / <strong>1.584×</strong>（148/148合格）</td>
      <td><strong>④精度一致修正（全単位評価化）</strong>：勾配系はいずれも 1.58〜1.76× と単一セル摂動系を大きく上回る局在性を示した（ただし CER は全手法 1,225〜1,799%、完全一致 0）</td>
    </tr>
  </tbody>
</table>
</div>

> **単位の注記：**旧実験4・実験5の要約JSONでは単語CERの比率（例：`17.912698`）がそのまま格納されており、[11月25日まとめ](../../../../../ASR/whisper_ig_reconstruction/notes/research_hub/summary-20261125.html) 等では `×100` した `1,791.27%` として報告されていました。新JSON `cer_pct_mean` は最初から `%` 値（例：`1,633.84%`）で保存されているため、上記比較表では両方 `%` 表記に統一しています。

---

<a id="sec6"></a>
## 6. 考察・解釈の限界・今後の示唆（卒論・発表への反映観点）

<div class="qa-block">
  <p><strong>注意：</strong>このセクションは前節までに整理した保存済み実測事実を土台とした <strong>考察（解釈・仮説）および運用方針の整理</strong> であり、確定事実（実測ログ）とは区別して読んでください。</p>
</div>

### 1. 得られた知見とメカニズムの考察（仮説）
1. **「1メルセル摂動」と「勾配・IG」の根本的な振る舞いの違い：**
   - **考察（仮説）：**実験5（Whisper）や実験6（<code>observe</code>）で <code>occlusion</code>・<code>lime</code>・<code>shap</code> の局在・選択性能が1セル化によって大きく低下した理由は、**高冗長な音声スペクトログラムでは「1メルビン×1フレーム（約10 ms×1帯域）」を1つだけ変えてもASRデコーダの対数尤度がほぼ変化しない（摂動応答のS/N比が極端に低くなる）** ためと解釈できます。一方、<code>sample_0002</code> において ESPnet 3モデルでは <code>occlusion</code> が 2.47〜2.53× の集中度を保った点から、128帯域＋大圧縮エンコーダを持つ Whisper ほど単一セル摂動に不感であるというアーキテクチャ差が示唆されます。
2. **「累積寄与90%」と「面積固定90%」の比較に見る面積バイアス：**
   - **実測に基づいた解釈：**実験6 <code>exp6_ig90</code> で <code>smoothgrad</code> や <code>saliency</code> が Reazon CER 28〜29%台と <code>ig_abs</code>（35.35%）を下回った結果には、①1セル化により勾配・Saliency系マップの空間精度が向上したこと、②累積寄与90%基準の <code>ig_abs</code> は重要セルへ寄与が鋭く集中しているために <strong>実面積 52.7%（<code>ig_pos</code> は 25.1%）しか音を残さなかった</strong> こと、の2つが重なっています。実際、同じ実験2の「面積60%統一」条件では <code>ig_median_abs</code>（31.69%, J=26.52 pp）と <code>ig_abs</code>（33.04%, J=18.06 pp）が <code>saliency</code>（34.33%）や <code>occlusion</code>（35.66%）をリードしており、**異なる面積条件をCER単独で直接比較しない設計配慮**が重要です。
3. **高SNR帯の振る舞いと実時間コストのトレードオフ：**
   - <code>new_snr10</code> で <code>ig_abs</code> が -15 dB から +30 dB まで一貫して音声セル側へ寄る一方、<code>occlusion</code> 等が +30 dB で負へ転じる現象は、音声エネルギーが大きいセルを「1つ消しても文脈から補完できてしまう」高SNR時の摂動飽和の影響と考えられます。
   - また、計算コスト面では Whisper の1セル実行が <code>exp2 + exp6</code> だけで **約1,666.7 GPU時間**（1ケース中央値 17〜19分、実験1-①で38.7分）を要しており、**実時間性・大量発話分析を要する場面では ESPnet 系や勾配1回/少ステップ法、あるいは適切なブロック設計との併用**が現実的です。

### 2. 本再計算（20261204_v1）の限界・注意点
- **SHAP 縮小の標本誤差：**1/18〜1/50 の層化抽出により、実験3（n=9）、実験5（n=10 / 区間9）、実験6 <code>confirm</code> 対比較（n=6）では統計的検出力が低く、<code>dev</code> 選定（Addition ②）も <code>dev_n=0</code> で実施見送りとなっています。旧版の全量SHAP（4×8タイル）と「同一土俵の直接比較」はできないため、必ず「粒度・順列数・標本数（n）が異なる」と明記する必要があります。
- **2D Grad-CAM / Rollout の非対応：**<span class="st-badge st-running">構造例外</span> Whisper は <code>gradcam</code> 非対応、全4モデルは <code>rollout</code> 本体が2D非対応であるため、補助派生（<code>gradcam_energy_aux</code>, <code>rollout_energy_aux</code>）の結果をオリジナル論文の Grad-CAM / Attention Rollout の性能として主張することはできません（しかも <code>rollout_energy_aux</code> は <code>share_rho = -0.557</code> とエネルギー重みの影響を強く受けています）。
- **保持率97% vs 90%の切り分け：**実験6の旧版と新版の差は「粒度変更」と「IG保持率変更」が同時に入っているため、実験3で別途残した「1セル＋97%履歴（<code>ig_abs</code> CER 33.54%）」や実験2「面積60%統一」の結果を参照して必ず2要因を切り分けて説明する必要があります。
- **欠測・失敗条件の影響：**実験2/6の <code>laborotv white_+0</code> 5発話（混合音認識空文字による <code>missing_target</code>）、および実験3 <code>gradcam_energy_aux</code> の2失敗は、難読・極端条件での限界ケースとして隠さず併記すべき対象です。

### 3. 卒論・発表スライドでの今後の数値採用方針（使い分け）
<div class="exp-card">
  <ul>
    <li><strong>主軸の数値として採用すべきもの（<code>20261204_v1</code>）：</strong>モデル間・手法間の <strong>1メルセル統一粒度</strong> での比較（実験1-①、実験2 60%統一、実験3 IG上限90%選定、実験4・5 <code>bf16/float32</code> バグ修正後、実験6 <code>exp6_ig90</code> の Addition ①② と10段階SNR <code>controlled.json</code>）。特に実験5は旧版の score mismatch 630件が解消された本版を正本とすべきです。</li>
    <li><strong>旧版（<a href="summary-20261125.html">11/25まとめ</a>）や補助履歴を併用・対比して語るべきもの：</strong>
      ①「粗い 4×8 ブロック摂動 vs 1セル摂動で何が起きるか」の対比（実験5でブロック摂動なら時間局在が出やすく、1セル摂動では感度崩壊が起きる議論）、
      ②「IGの最大実用保持帯域（累積97%保持・面積制限なし寄り）での到達CER」を論じる場合は実験3 <code>settings.json</code>（97%選）や旧実験6 <code>ig_abs</code>（29.43%）を条件明記の上で参照、
      ③「SHAP全量（n≈4,000）での傾向」を参考値として述べる場合は旧4×8条件である旨を添えて参照。</li>
  </ul>
</div>
