# XAIの再構成設定選定と追加①〜③

確認日 2026-12-01。本実験（追加③の −15〜+30 dB・5 dB刻み10段階拡張を含む）の計算は完了しました。失敗・欠測を下の表に含めています。

DeepLIFTとLRPは対象モデルのattention・LayerNorm等の伝播規則が未検証で、未実施です。Grad-CAMとRolloutは時間地図です。絶対IGとの比較は最適化済み設定同士の比較で、保持面積は手法ごとに異なります。

研究サーバ版の図・試聴・メル

## 設定選定のための10発話比較

開発用10発話に白色・交通雑音を各5発話、−5・0・+10 dBで1条件ずつ割り当てました。同じ混合音と生成ASRで候補を比較し、Reazonの発話平均CERを4生成ASRで等重みに集計しました。各手法の全候補でCER・MAEが揃った組を使い、同率のときは波形MAEが小さい方を採用しました。波形MAEはクリーン音声との共通ゲイン・同長波形の平均絶対差です。IGの設定値は有効メルセルの累積寄与率、その他は保持面積率、時間地図では時間区画数の保持率です。OcclusionとSHAPの区画は周波数4×時間8に固定し、乱数シード、特徴量の基準と推論予算も候補間で共通にしました。

採用設定　絶対IG 97%, 正IG 97%, Occlusion 90%, Permutation SHAP 90%, LIME 90%, Saliency 90%, Input × Gradient 90%, SmoothGrad 90%, Grad-CAM 90%, Attention Rollout 90%

| 手法 | 設定 | 選定 | 平均CER | 平均MAE | 有効組 | 順位集計組 | 欠測組 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 絶対IG | 97% | 採用 | 33.39% <meter aria-label="平均CER" min="0" max="1.0" value="0.3339169816504775">33.39%</meter> | 0.03837 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.038368870173675046">0.03837</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| 絶対IG | 95% | — | 36.85% <meter aria-label="平均CER" min="0" max="1.0" value="0.3685311411482687">36.85%</meter> | 0.03664 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.03664411569622068">0.03664</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| 絶対IG | 90% | — | 40.34% <meter aria-label="平均CER" min="0" max="1.0" value="0.4033899449794191">40.34%</meter> | 0.03369 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.03368994228933146">0.03369</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| 絶対IG | 85% | — | 42.79% <meter aria-label="平均CER" min="0" max="1.0" value="0.42787178100269535">42.79%</meter> | 0.03160 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.03159621500151982">0.03160</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| 絶対IG | 80% | — | 45.18% <meter aria-label="平均CER" min="0" max="1.0" value="0.4517590492252017">45.18%</meter> | 0.03004 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.030040768067257823">0.03004</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| 絶対IG | 75% | — | 47.86% <meter aria-label="平均CER" min="0" max="1.0" value="0.4786225467322414">47.86%</meter> | 0.02892 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.02892361270561542">0.02892</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| 絶対IG | 70% | — | 50.54% <meter aria-label="平均CER" min="0" max="1.0" value="0.5053857700872034">50.54%</meter> | 0.02811 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.02810823897706682">0.02811</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| 絶対IG | 60% | — | 57.14% <meter aria-label="平均CER" min="0" max="1.0" value="0.571416012165919">57.14%</meter> | 0.02694 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.026942443344623347">0.02694</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| 絶対IG | 50% | — | 65.05% <meter aria-label="平均CER" min="0" max="1.0" value="0.6505249140847233">65.05%</meter> | 0.02655 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.026549720736380275">0.02655</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| 正IG | 97% | 採用 | 44.06% <meter aria-label="平均CER" min="0" max="1.0" value="0.44057729845341737">44.06%</meter> | 0.02911 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.02911102329950696">0.02911</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| 正IG | 95% | — | 47.24% <meter aria-label="平均CER" min="0" max="1.0" value="0.47240643343781663">47.24%</meter> | 0.02848 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.028478830099140297">0.02848</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| 正IG | 90% | — | 47.02% <meter aria-label="平均CER" min="0" max="1.0" value="0.47024784861975827">47.02%</meter> | 0.02735 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.027354319680275845">0.02735</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| 正IG | 85% | — | 48.28% <meter aria-label="平均CER" min="0" max="1.0" value="0.48279307308306135">48.28%</meter> | 0.02652 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.02652376586450716">0.02652</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| 正IG | 80% | — | 50.08% <meter aria-label="平均CER" min="0" max="1.0" value="0.5008481927831885">50.08%</meter> | 0.02596 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.02595856557288688">0.02596</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| 正IG | 75% | — | 52.36% <meter aria-label="平均CER" min="0" max="1.0" value="0.5236440090464893">52.36%</meter> | 0.02568 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.02568349475028576">0.02568</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| 正IG | 70% | — | 53.96% <meter aria-label="平均CER" min="0" max="1.0" value="0.5396472528011717">53.96%</meter> | 0.02553 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.025533907954285534">0.02553</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| 正IG | 60% | — | 62.62% <meter aria-label="平均CER" min="0" max="1.0" value="0.6261812323917636">62.62%</meter> | 0.02558 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.025582855807706223">0.02558</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| 正IG | 50% | — | 70.48% <meter aria-label="平均CER" min="0" max="1.0" value="0.704838917332963">70.48%</meter> | 0.02603 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.026027658458506388">0.02603</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| Occlusion | 30% | — | 87.61% <meter aria-label="平均CER" min="0" max="1.0" value="0.876109808433511">87.61%</meter> | 0.03477 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.034765388741515364">0.03477</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| Occlusion | 45% | — | 81.22% <meter aria-label="平均CER" min="0" max="1.0" value="0.8121552353511673">81.22%</meter> | 0.03704 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.03703823954247974">0.03704</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| Occlusion | 60% | — | 75.20% <meter aria-label="平均CER" min="0" max="1.0" value="0.7519673431799524">75.20%</meter> | 0.03950 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.039499644778811814">0.03950</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| Occlusion | 75% | — | 57.26% <meter aria-label="平均CER" min="0" max="1.0" value="0.5725938407770516">57.26%</meter> | 0.04263 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.0426294938754324">0.04263</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| Occlusion | 90% | 採用 | 45.29% <meter aria-label="平均CER" min="0" max="1.0" value="0.4528601704653095">45.29%</meter> | 0.04465 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.04464955477192119">0.04465</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| Permutation SHAP | 30% | — | 81.45% <meter aria-label="平均CER" min="0" max="1.0" value="0.8145196237650015">81.45%</meter> | 0.03092 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.030916109651804323">0.03092</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| Permutation SHAP | 45% | — | 74.41% <meter aria-label="平均CER" min="0" max="1.0" value="0.7440582673405697">74.41%</meter> | 0.03393 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.0339330775065323">0.03393</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| Permutation SHAP | 60% | — | 63.62% <meter aria-label="平均CER" min="0" max="1.0" value="0.6361871120895657">63.62%</meter> | 0.03735 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.03735124758188027">0.03735</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| Permutation SHAP | 75% | — | 56.03% <meter aria-label="平均CER" min="0" max="1.0" value="0.5602652005814037">56.03%</meter> | 0.04083 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.040833379074648485">0.04083</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| Permutation SHAP | 90% | 採用 | 42.63% <meter aria-label="平均CER" min="0" max="1.0" value="0.4263284311034471">42.63%</meter> | 0.04427 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.04427011272598825">0.04427</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| LIME | 30% | — | 84.77% <meter aria-label="平均CER" min="0" max="1.0" value="0.8477456186169022">84.77%</meter> | 0.03252 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.03252490279799056">0.03252</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| LIME | 45% | — | 75.53% <meter aria-label="平均CER" min="0" max="1.0" value="0.7552571273889076">75.53%</meter> | 0.03561 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.03560762037657173">0.03561</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| LIME | 60% | — | 69.53% <meter aria-label="平均CER" min="0" max="1.0" value="0.6952763274529179">69.53%</meter> | 0.03760 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.037596886830444466">0.03760</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| LIME | 75% | — | 56.32% <meter aria-label="平均CER" min="0" max="1.0" value="0.5631841664998235">56.32%</meter> | 0.04116 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.041158544774174466">0.04116</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| LIME | 90% | 採用 | 43.52% <meter aria-label="平均CER" min="0" max="1.0" value="0.43523605110138036">43.52%</meter> | 0.04433 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.04433458279814591">0.04433</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| Saliency | 30% | — | 91.63% <meter aria-label="平均CER" min="0" max="1.0" value="0.9162634894967722">91.63%</meter> | 0.03570 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.035704987501267424">0.03570</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| Saliency | 45% | — | 84.03% <meter aria-label="平均CER" min="0" max="1.0" value="0.8403232338929936">84.03%</meter> | 0.03677 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.036770327658464164">0.03677</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| Saliency | 60% | — | 74.25% <meter aria-label="平均CER" min="0" max="1.0" value="0.742492222326275">74.25%</meter> | 0.03789 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.037887098847666605">0.03789</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| Saliency | 75% | — | 61.48% <meter aria-label="平均CER" min="0" max="1.0" value="0.6148087561642283">61.48%</meter> | 0.04072 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.040717160493117">0.04072</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| Saliency | 90% | 採用 | 43.42% <meter aria-label="平均CER" min="0" max="1.0" value="0.4342385271979528">43.42%</meter> | 0.04405 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.04405449097946942">0.04405</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| Input × Gradient | 30% | — | 92.80% <meter aria-label="平均CER" min="0" max="1.0" value="0.9280075227893456">92.80%</meter> | 0.03576 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.03576327698070074">0.03576</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| Input × Gradient | 45% | — | 89.70% <meter aria-label="平均CER" min="0" max="1.0" value="0.896969175764106">89.70%</meter> | 0.03700 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.03699649638140074">0.03700</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| Input × Gradient | 60% | — | 81.26% <meter aria-label="平均CER" min="0" max="1.0" value="0.8126381799847007">81.26%</meter> | 0.03889 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.0388929582291466">0.03889</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| Input × Gradient | 75% | — | 70.25% <meter aria-label="平均CER" min="0" max="1.0" value="0.702463133080234">70.25%</meter> | 0.04191 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.0419059263258985">0.04191</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| Input × Gradient | 90% | 採用 | 50.08% <meter aria-label="平均CER" min="0" max="1.0" value="0.5008207200773004">50.08%</meter> | 0.04489 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.04489191434282966">0.04489</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| SmoothGrad | 30% | — | 92.70% <meter aria-label="平均CER" min="0" max="1.0" value="0.9270237851572704">92.70%</meter> | 0.03497 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.03497488333507226">0.03497</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| SmoothGrad | 45% | — | 84.76% <meter aria-label="平均CER" min="0" max="1.0" value="0.8475907382560329">84.76%</meter> | 0.03702 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.037017560494574595">0.03702</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| SmoothGrad | 60% | — | 75.04% <meter aria-label="平均CER" min="0" max="1.0" value="0.7504198901041532">75.04%</meter> | 0.03767 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.03767074619800061">0.03767</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| SmoothGrad | 75% | — | 64.21% <meter aria-label="平均CER" min="0" max="1.0" value="0.6421406494882758">64.21%</meter> | 0.04028 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.04028130550145663">0.04028</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| SmoothGrad | 90% | 採用 | 42.26% <meter aria-label="平均CER" min="0" max="1.0" value="0.4225883246808092">42.26%</meter> | 0.04330 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.043295014807797794">0.04330</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| Grad-CAM | 30% | — | 94.16% <meter aria-label="平均CER" min="0" max="1.0" value="0.9416065801650041">94.16%</meter> | 0.03583 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.035830882090831684">0.03583</meter> | 35 / 40 <meter aria-label="有効組" min="0" max="40" value="35">35 / 40</meter> | 35 | 5 |
| Grad-CAM | 45% | — | 86.54% <meter aria-label="平均CER" min="0" max="1.0" value="0.8654078332996572">86.54%</meter> | 0.03734 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.037340610060386255">0.03734</meter> | 35 / 40 <meter aria-label="有効組" min="0" max="40" value="35">35 / 40</meter> | 35 | 5 |
| Grad-CAM | 60% | — | 77.99% <meter aria-label="平均CER" min="0" max="1.0" value="0.7798820808791237">77.99%</meter> | 0.03859 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.03859116699188715">0.03859</meter> | 35 / 40 <meter aria-label="有効組" min="0" max="40" value="35">35 / 40</meter> | 35 | 5 |
| Grad-CAM | 75% | — | 57.80% <meter aria-label="平均CER" min="0" max="1.0" value="0.578026301330809">57.80%</meter> | 0.04243 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.042426461831185855">0.04243</meter> | 35 / 40 <meter aria-label="有効組" min="0" max="40" value="35">35 / 40</meter> | 35 | 5 |
| Grad-CAM | 90% | 採用 | 47.29% <meter aria-label="平均CER" min="0" max="1.0" value="0.47289085796538644">47.29%</meter> | 0.04432 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.04431949639619088">0.04432</meter> | 35 / 40 <meter aria-label="有効組" min="0" max="40" value="35">35 / 40</meter> | 35 | 5 |
| Attention Rollout | 30% | — | 88.53% <meter aria-label="平均CER" min="0" max="1.0" value="0.8852918259301598">88.53%</meter> | 0.03448 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.03447553869850817">0.03448</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| Attention Rollout | 45% | — | 83.97% <meter aria-label="平均CER" min="0" max="1.0" value="0.8396786658769422">83.97%</meter> | 0.03622 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.03621537976360122">0.03622</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| Attention Rollout | 60% | — | 77.56% <meter aria-label="平均CER" min="0" max="1.0" value="0.7756457197274679">77.56%</meter> | 0.03770 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.03770105609584079">0.03770</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| Attention Rollout | 75% | — | 55.50% <meter aria-label="平均CER" min="0" max="1.0" value="0.5550064542304259">55.50%</meter> | 0.04068 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.040682083679358605">0.04068</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |
| Attention Rollout | 90% | 採用 | 37.81% <meter aria-label="平均CER" min="0" max="1.0" value="0.37808660624072493">37.81%</meter> | 0.04319 <meter aria-label="平均MAE" min="0" max="0.04489191434282966" value="0.04318649028139499">0.04319</meter> | 37 / 40 <meter aria-label="有効組" min="0" max="40" value="37">37 / 40</meter> | 37 | 3 |

<details>
<summary>生成ASR別の候補成績</summary>

<div class='table-wrap'><table><thead><tr><th>手法</th><th>設定</th><th>生成ASR</th><th>平均CER</th><th>平均MAE</th><th>有効組</th><th>候補共通組</th></tr></thead><tbody>
<tr><td>絶対IG</td><td>97%</td><td>CSJ Transformer</td><td>31.70%</td><td>0.03838</td><td>10</td><td>10</td></tr>
<tr><td>絶対IG</td><td>97%</td><td>CSJ Conformer</td><td>37.39%</td><td>0.04147</td><td>9</td><td>9</td></tr>
<tr><td>絶対IG</td><td>97%</td><td>LaboroTV Conformer</td><td>34.28%</td><td>0.03399</td><td>8</td><td>8</td></tr>
<tr><td>絶対IG</td><td>97%</td><td>Whisper large-v3</td><td>30.20%</td><td>0.03964</td><td>10</td><td>10</td></tr>
<tr><td>絶対IG</td><td>95%</td><td>CSJ Transformer</td><td>39.55%</td><td>0.03690</td><td>10</td><td>10</td></tr>
<tr><td>絶対IG</td><td>95%</td><td>CSJ Conformer</td><td>41.01%</td><td>0.03987</td><td>9</td><td>9</td></tr>
<tr><td>絶対IG</td><td>95%</td><td>LaboroTV Conformer</td><td>33.10%</td><td>0.03203</td><td>8</td><td>8</td></tr>
<tr><td>絶対IG</td><td>95%</td><td>Whisper large-v3</td><td>33.76%</td><td>0.03777</td><td>10</td><td>10</td></tr>
<tr><td>絶対IG</td><td>90%</td><td>CSJ Transformer</td><td>42.65%</td><td>0.03460</td><td>10</td><td>10</td></tr>
<tr><td>絶対IG</td><td>90%</td><td>CSJ Conformer</td><td>46.73%</td><td>0.03706</td><td>9</td><td>9</td></tr>
<tr><td>絶対IG</td><td>90%</td><td>LaboroTV Conformer</td><td>30.83%</td><td>0.02881</td><td>8</td><td>8</td></tr>
<tr><td>絶対IG</td><td>90%</td><td>Whisper large-v3</td><td>41.14%</td><td>0.03429</td><td>10</td><td>10</td></tr>
<tr><td>絶対IG</td><td>85%</td><td>CSJ Transformer</td><td>42.89%</td><td>0.03285</td><td>10</td><td>10</td></tr>
<tr><td>絶対IG</td><td>85%</td><td>CSJ Conformer</td><td>51.48%</td><td>0.03515</td><td>9</td><td>9</td></tr>
<tr><td>絶対IG</td><td>85%</td><td>LaboroTV Conformer</td><td>32.40%</td><td>0.02657</td><td>8</td><td>8</td></tr>
<tr><td>絶対IG</td><td>85%</td><td>Whisper large-v3</td><td>44.38%</td><td>0.03181</td><td>10</td><td>10</td></tr>
<tr><td>絶対IG</td><td>80%</td><td>CSJ Transformer</td><td>49.10%</td><td>0.03166</td><td>10</td><td>10</td></tr>
<tr><td>絶対IG</td><td>80%</td><td>CSJ Conformer</td><td>51.80%</td><td>0.03374</td><td>9</td><td>9</td></tr>
<tr><td>絶対IG</td><td>80%</td><td>LaboroTV Conformer</td><td>34.46%</td><td>0.02503</td><td>8</td><td>8</td></tr>
<tr><td>絶対IG</td><td>80%</td><td>Whisper large-v3</td><td>45.35%</td><td>0.02973</td><td>10</td><td>10</td></tr>
<tr><td>絶対IG</td><td>75%</td><td>CSJ Transformer</td><td>50.06%</td><td>0.03084</td><td>10</td><td>10</td></tr>
<tr><td>絶対IG</td><td>75%</td><td>CSJ Conformer</td><td>52.29%</td><td>0.03266</td><td>9</td><td>9</td></tr>
<tr><td>絶対IG</td><td>75%</td><td>LaboroTV Conformer</td><td>35.95%</td><td>0.02410</td><td>8</td><td>8</td></tr>
<tr><td>絶対IG</td><td>75%</td><td>Whisper large-v3</td><td>53.15%</td><td>0.02809</td><td>10</td><td>10</td></tr>
<tr><td>絶対IG</td><td>70%</td><td>CSJ Transformer</td><td>49.26%</td><td>0.03022</td><td>10</td><td>10</td></tr>
<tr><td>絶対IG</td><td>70%</td><td>CSJ Conformer</td><td>59.30%</td><td>0.03180</td><td>9</td><td>9</td></tr>
<tr><td>絶対IG</td><td>70%</td><td>LaboroTV Conformer</td><td>39.56%</td><td>0.02354</td><td>8</td><td>8</td></tr>
<tr><td>絶対IG</td><td>70%</td><td>Whisper large-v3</td><td>54.04%</td><td>0.02688</td><td>10</td><td>10</td></tr>
<tr><td>絶対IG</td><td>60%</td><td>CSJ Transformer</td><td>56.25%</td><td>0.02944</td><td>10</td><td>10</td></tr>
<tr><td>絶対IG</td><td>60%</td><td>CSJ Conformer</td><td>66.76%</td><td>0.03063</td><td>9</td><td>9</td></tr>
<tr><td>絶対IG</td><td>60%</td><td>LaboroTV Conformer</td><td>47.92%</td><td>0.02286</td><td>8</td><td>8</td></tr>
<tr><td>絶対IG</td><td>60%</td><td>Whisper large-v3</td><td>57.63%</td><td>0.02484</td><td>10</td><td>10</td></tr>
<tr><td>絶対IG</td><td>50%</td><td>CSJ Transformer</td><td>74.99%</td><td>0.02906</td><td>10</td><td>10</td></tr>
<tr><td>絶対IG</td><td>50%</td><td>CSJ Conformer</td><td>65.02%</td><td>0.02993</td><td>9</td><td>9</td></tr>
<tr><td>絶対IG</td><td>50%</td><td>LaboroTV Conformer</td><td>50.02%</td><td>0.02331</td><td>8</td><td>8</td></tr>
<tr><td>絶対IG</td><td>50%</td><td>Whisper large-v3</td><td>70.17%</td><td>0.02389</td><td>10</td><td>10</td></tr>
<tr><td>正IG</td><td>97%</td><td>CSJ Transformer</td><td>41.92%</td><td>0.03024</td><td>10</td><td>10</td></tr>
<tr><td>正IG</td><td>97%</td><td>CSJ Conformer</td><td>55.00%</td><td>0.03079</td><td>9</td><td>9</td></tr>
<tr><td>正IG</td><td>97%</td><td>LaboroTV Conformer</td><td>32.30%</td><td>0.02550</td><td>8</td><td>8</td></tr>
<tr><td>正IG</td><td>97%</td><td>Whisper large-v3</td><td>47.01%</td><td>0.02992</td><td>10</td><td>10</td></tr>
<tr><td>正IG</td><td>95%</td><td>CSJ Transformer</td><td>46.53%</td><td>0.02983</td><td>10</td><td>10</td></tr>
<tr><td>正IG</td><td>95%</td><td>CSJ Conformer</td><td>64.22%</td><td>0.03043</td><td>9</td><td>9</td></tr>
<tr><td>正IG</td><td>95%</td><td>LaboroTV Conformer</td><td>32.05%</td><td>0.02474</td><td>8</td><td>8</td></tr>
<tr><td>正IG</td><td>95%</td><td>Whisper large-v3</td><td>46.17%</td><td>0.02891</td><td>10</td><td>10</td></tr>
<tr><td>正IG</td><td>90%</td><td>CSJ Transformer</td><td>44.84%</td><td>0.02923</td><td>10</td><td>10</td></tr>
<tr><td>正IG</td><td>90%</td><td>CSJ Conformer</td><td>60.09%</td><td>0.02959</td><td>9</td><td>9</td></tr>
<tr><td>正IG</td><td>90%</td><td>LaboroTV Conformer</td><td>35.43%</td><td>0.02355</td><td>8</td><td>8</td></tr>
<tr><td>正IG</td><td>90%</td><td>Whisper large-v3</td><td>47.74%</td><td>0.02704</td><td>10</td><td>10</td></tr>
<tr><td>正IG</td><td>85%</td><td>CSJ Transformer</td><td>45.95%</td><td>0.02863</td><td>10</td><td>10</td></tr>
<tr><td>正IG</td><td>85%</td><td>CSJ Conformer</td><td>63.09%</td><td>0.02901</td><td>9</td><td>9</td></tr>
<tr><td>正IG</td><td>85%</td><td>LaboroTV Conformer</td><td>36.54%</td><td>0.02283</td><td>8</td><td>8</td></tr>
<tr><td>正IG</td><td>85%</td><td>Whisper large-v3</td><td>47.55%</td><td>0.02563</td><td>10</td><td>10</td></tr>
<tr><td>正IG</td><td>80%</td><td>CSJ Transformer</td><td>52.92%</td><td>0.02825</td><td>10</td><td>10</td></tr>
<tr><td>正IG</td><td>80%</td><td>CSJ Conformer</td><td>65.10%</td><td>0.02868</td><td>9</td><td>9</td></tr>
<tr><td>正IG</td><td>80%</td><td>LaboroTV Conformer</td><td>35.27%</td><td>0.02230</td><td>8</td><td>8</td></tr>
<tr><td>正IG</td><td>80%</td><td>Whisper large-v3</td><td>47.05%</td><td>0.02461</td><td>10</td><td>10</td></tr>
<tr><td>正IG</td><td>75%</td><td>CSJ Transformer</td><td>50.57%</td><td>0.02805</td><td>10</td><td>10</td></tr>
<tr><td>正IG</td><td>75%</td><td>CSJ Conformer</td><td>66.77%</td><td>0.02855</td><td>9</td><td>9</td></tr>
<tr><td>正IG</td><td>75%</td><td>LaboroTV Conformer</td><td>42.30%</td><td>0.02225</td><td>8</td><td>8</td></tr>
<tr><td>正IG</td><td>75%</td><td>Whisper large-v3</td><td>49.83%</td><td>0.02389</td><td>10</td><td>10</td></tr>
<tr><td>正IG</td><td>70%</td><td>CSJ Transformer</td><td>57.66%</td><td>0.02802</td><td>10</td><td>10</td></tr>
<tr><td>正IG</td><td>70%</td><td>CSJ Conformer</td><td>64.07%</td><td>0.02850</td><td>9</td><td>9</td></tr>
<tr><td>正IG</td><td>70%</td><td>LaboroTV Conformer</td><td>42.20%</td><td>0.02227</td><td>8</td><td>8</td></tr>
<tr><td>正IG</td><td>70%</td><td>Whisper large-v3</td><td>51.93%</td><td>0.02334</td><td>10</td><td>10</td></tr>
<tr><td>正IG</td><td>60%</td><td>CSJ Transformer</td><td>64.40%</td><td>0.02809</td><td>10</td><td>10</td></tr>
<tr><td>正IG</td><td>60%</td><td>CSJ Conformer</td><td>72.15%</td><td>0.02849</td><td>9</td><td>9</td></tr>
<tr><td>正IG</td><td>60%</td><td>LaboroTV Conformer</td><td>50.29%</td><td>0.02292</td><td>8</td><td>8</td></tr>
<tr><td>正IG</td><td>60%</td><td>Whisper large-v3</td><td>63.63%</td><td>0.02283</td><td>10</td><td>10</td></tr>
<tr><td>正IG</td><td>50%</td><td>CSJ Transformer</td><td>78.06%</td><td>0.02832</td><td>10</td><td>10</td></tr>
<tr><td>正IG</td><td>50%</td><td>CSJ Conformer</td><td>72.08%</td><td>0.02870</td><td>9</td><td>9</td></tr>
<tr><td>正IG</td><td>50%</td><td>LaboroTV Conformer</td><td>57.71%</td><td>0.02384</td><td>8</td><td>8</td></tr>
<tr><td>正IG</td><td>50%</td><td>Whisper large-v3</td><td>74.09%</td><td>0.02325</td><td>10</td><td>10</td></tr>
<tr><td>Occlusion</td><td>30%</td><td>CSJ Transformer</td><td>90.70%</td><td>0.03354</td><td>10</td><td>10</td></tr>
<tr><td>Occlusion</td><td>30%</td><td>CSJ Conformer</td><td>92.16%</td><td>0.04130</td><td>9</td><td>9</td></tr>
<tr><td>Occlusion</td><td>30%</td><td>LaboroTV Conformer</td><td>81.97%</td><td>0.03429</td><td>8</td><td>8</td></tr>
<tr><td>Occlusion</td><td>30%</td><td>Whisper large-v3</td><td>85.61%</td><td>0.02993</td><td>10</td><td>10</td></tr>
<tr><td>Occlusion</td><td>45%</td><td>CSJ Transformer</td><td>85.49%</td><td>0.03532</td><td>10</td><td>10</td></tr>
<tr><td>Occlusion</td><td>45%</td><td>CSJ Conformer</td><td>86.77%</td><td>0.04424</td><td>9</td><td>9</td></tr>
<tr><td>Occlusion</td><td>45%</td><td>LaboroTV Conformer</td><td>80.38%</td><td>0.03550</td><td>8</td><td>8</td></tr>
<tr><td>Occlusion</td><td>45%</td><td>Whisper large-v3</td><td>72.22%</td><td>0.03310</td><td>10</td><td>10</td></tr>
<tr><td>Occlusion</td><td>60%</td><td>CSJ Transformer</td><td>74.14%</td><td>0.03759</td><td>10</td><td>10</td></tr>
<tr><td>Occlusion</td><td>60%</td><td>CSJ Conformer</td><td>79.52%</td><td>0.04542</td><td>9</td><td>9</td></tr>
<tr><td>Occlusion</td><td>60%</td><td>LaboroTV Conformer</td><td>74.72%</td><td>0.03744</td><td>8</td><td>8</td></tr>
<tr><td>Occlusion</td><td>60%</td><td>Whisper large-v3</td><td>72.41%</td><td>0.03755</td><td>10</td><td>10</td></tr>
<tr><td>Occlusion</td><td>75%</td><td>CSJ Transformer</td><td>57.08%</td><td>0.04138</td><td>10</td><td>10</td></tr>
<tr><td>Occlusion</td><td>75%</td><td>CSJ Conformer</td><td>58.69%</td><td>0.04710</td><td>9</td><td>9</td></tr>
<tr><td>Occlusion</td><td>75%</td><td>LaboroTV Conformer</td><td>63.48%</td><td>0.04063</td><td>8</td><td>8</td></tr>
<tr><td>Occlusion</td><td>75%</td><td>Whisper large-v3</td><td>49.79%</td><td>0.04142</td><td>10</td><td>10</td></tr>
<tr><td>Occlusion</td><td>90%</td><td>CSJ Transformer</td><td>41.85%</td><td>0.04438</td><td>10</td><td>10</td></tr>
<tr><td>Occlusion</td><td>90%</td><td>CSJ Conformer</td><td>46.09%</td><td>0.04789</td><td>9</td><td>9</td></tr>
<tr><td>Occlusion</td><td>90%</td><td>LaboroTV Conformer</td><td>46.76%</td><td>0.04180</td><td>8</td><td>8</td></tr>
<tr><td>Occlusion</td><td>90%</td><td>Whisper large-v3</td><td>46.45%</td><td>0.04453</td><td>10</td><td>10</td></tr>
<tr><td>Permutation SHAP</td><td>30%</td><td>CSJ Transformer</td><td>80.75%</td><td>0.02842</td><td>10</td><td>10</td></tr>
<tr><td>Permutation SHAP</td><td>30%</td><td>CSJ Conformer</td><td>82.39%</td><td>0.03349</td><td>9</td><td>9</td></tr>
<tr><td>Permutation SHAP</td><td>30%</td><td>LaboroTV Conformer</td><td>85.36%</td><td>0.03203</td><td>8</td><td>8</td></tr>
<tr><td>Permutation SHAP</td><td>30%</td><td>Whisper large-v3</td><td>77.31%</td><td>0.02972</td><td>10</td><td>10</td></tr>
<tr><td>Permutation SHAP</td><td>45%</td><td>CSJ Transformer</td><td>69.07%</td><td>0.03078</td><td>10</td><td>10</td></tr>
<tr><td>Permutation SHAP</td><td>45%</td><td>CSJ Conformer</td><td>76.51%</td><td>0.03633</td><td>9</td><td>9</td></tr>
<tr><td>Permutation SHAP</td><td>45%</td><td>LaboroTV Conformer</td><td>76.62%</td><td>0.03461</td><td>8</td><td>8</td></tr>
<tr><td>Permutation SHAP</td><td>45%</td><td>Whisper large-v3</td><td>75.43%</td><td>0.03402</td><td>10</td><td>10</td></tr>
<tr><td>Permutation SHAP</td><td>60%</td><td>CSJ Transformer</td><td>61.27%</td><td>0.03506</td><td>10</td><td>10</td></tr>
<tr><td>Permutation SHAP</td><td>60%</td><td>CSJ Conformer</td><td>66.01%</td><td>0.03933</td><td>9</td><td>9</td></tr>
<tr><td>Permutation SHAP</td><td>60%</td><td>LaboroTV Conformer</td><td>59.70%</td><td>0.03669</td><td>8</td><td>8</td></tr>
<tr><td>Permutation SHAP</td><td>60%</td><td>Whisper large-v3</td><td>67.50%</td><td>0.03833</td><td>10</td><td>10</td></tr>
<tr><td>Permutation SHAP</td><td>75%</td><td>CSJ Transformer</td><td>52.75%</td><td>0.04002</td><td>10</td><td>10</td></tr>
<tr><td>Permutation SHAP</td><td>75%</td><td>CSJ Conformer</td><td>55.65%</td><td>0.04347</td><td>9</td><td>9</td></tr>
<tr><td>Permutation SHAP</td><td>75%</td><td>LaboroTV Conformer</td><td>56.13%</td><td>0.03941</td><td>8</td><td>8</td></tr>
<tr><td>Permutation SHAP</td><td>75%</td><td>Whisper large-v3</td><td>59.58%</td><td>0.04044</td><td>10</td><td>10</td></tr>
<tr><td>Permutation SHAP</td><td>90%</td><td>CSJ Transformer</td><td>42.12%</td><td>0.04359</td><td>10</td><td>10</td></tr>
<tr><td>Permutation SHAP</td><td>90%</td><td>CSJ Conformer</td><td>41.94%</td><td>0.04702</td><td>9</td><td>9</td></tr>
<tr><td>Permutation SHAP</td><td>90%</td><td>LaboroTV Conformer</td><td>47.87%</td><td>0.04247</td><td>8</td><td>8</td></tr>
<tr><td>Permutation SHAP</td><td>90%</td><td>Whisper large-v3</td><td>38.61%</td><td>0.04400</td><td>10</td><td>10</td></tr>
<tr><td>LIME</td><td>30%</td><td>CSJ Transformer</td><td>87.72%</td><td>0.03191</td><td>10</td><td>10</td></tr>
<tr><td>LIME</td><td>30%</td><td>CSJ Conformer</td><td>89.24%</td><td>0.03708</td><td>9</td><td>9</td></tr>
<tr><td>LIME</td><td>30%</td><td>LaboroTV Conformer</td><td>85.19%</td><td>0.03172</td><td>8</td><td>8</td></tr>
<tr><td>LIME</td><td>30%</td><td>Whisper large-v3</td><td>76.94%</td><td>0.02939</td><td>10</td><td>10</td></tr>
<tr><td>LIME</td><td>45%</td><td>CSJ Transformer</td><td>72.45%</td><td>0.03461</td><td>10</td><td>10</td></tr>
<tr><td>LIME</td><td>45%</td><td>CSJ Conformer</td><td>77.83%</td><td>0.03910</td><td>9</td><td>9</td></tr>
<tr><td>LIME</td><td>45%</td><td>LaboroTV Conformer</td><td>74.79%</td><td>0.03483</td><td>8</td><td>8</td></tr>
<tr><td>LIME</td><td>45%</td><td>Whisper large-v3</td><td>77.04%</td><td>0.03389</td><td>10</td><td>10</td></tr>
<tr><td>LIME</td><td>60%</td><td>CSJ Transformer</td><td>63.32%</td><td>0.03634</td><td>10</td><td>10</td></tr>
<tr><td>LIME</td><td>60%</td><td>CSJ Conformer</td><td>73.52%</td><td>0.04014</td><td>9</td><td>9</td></tr>
<tr><td>LIME</td><td>60%</td><td>LaboroTV Conformer</td><td>69.21%</td><td>0.03716</td><td>8</td><td>8</td></tr>
<tr><td>LIME</td><td>60%</td><td>Whisper large-v3</td><td>72.06%</td><td>0.03675</td><td>10</td><td>10</td></tr>
<tr><td>LIME</td><td>75%</td><td>CSJ Transformer</td><td>49.74%</td><td>0.04068</td><td>10</td><td>10</td></tr>
<tr><td>LIME</td><td>75%</td><td>CSJ Conformer</td><td>64.87%</td><td>0.04303</td><td>9</td><td>9</td></tr>
<tr><td>LIME</td><td>75%</td><td>LaboroTV Conformer</td><td>52.91%</td><td>0.03944</td><td>8</td><td>8</td></tr>
<tr><td>LIME</td><td>75%</td><td>Whisper large-v3</td><td>57.76%</td><td>0.04148</td><td>10</td><td>10</td></tr>
<tr><td>LIME</td><td>90%</td><td>CSJ Transformer</td><td>38.29%</td><td>0.04424</td><td>10</td><td>10</td></tr>
<tr><td>LIME</td><td>90%</td><td>CSJ Conformer</td><td>47.99%</td><td>0.04739</td><td>9</td><td>9</td></tr>
<tr><td>LIME</td><td>90%</td><td>LaboroTV Conformer</td><td>40.97%</td><td>0.04149</td><td>8</td><td>8</td></tr>
<tr><td>LIME</td><td>90%</td><td>Whisper large-v3</td><td>46.84%</td><td>0.04421</td><td>10</td><td>10</td></tr>
<tr><td>Saliency</td><td>30%</td><td>CSJ Transformer</td><td>90.73%</td><td>0.03385</td><td>10</td><td>10</td></tr>
<tr><td>Saliency</td><td>30%</td><td>CSJ Conformer</td><td>88.99%</td><td>0.03427</td><td>9</td><td>9</td></tr>
<tr><td>Saliency</td><td>30%</td><td>LaboroTV Conformer</td><td>90.64%</td><td>0.03807</td><td>8</td><td>8</td></tr>
<tr><td>Saliency</td><td>30%</td><td>Whisper large-v3</td><td>96.15%</td><td>0.03663</td><td>10</td><td>10</td></tr>
<tr><td>Saliency</td><td>45%</td><td>CSJ Transformer</td><td>83.53%</td><td>0.03470</td><td>10</td><td>10</td></tr>
<tr><td>Saliency</td><td>45%</td><td>CSJ Conformer</td><td>85.27%</td><td>0.03689</td><td>9</td><td>9</td></tr>
<tr><td>Saliency</td><td>45%</td><td>LaboroTV Conformer</td><td>82.30%</td><td>0.03797</td><td>8</td><td>8</td></tr>
<tr><td>Saliency</td><td>45%</td><td>Whisper large-v3</td><td>85.03%</td><td>0.03752</td><td>10</td><td>10</td></tr>
<tr><td>Saliency</td><td>60%</td><td>CSJ Transformer</td><td>71.74%</td><td>0.03595</td><td>10</td><td>10</td></tr>
<tr><td>Saliency</td><td>60%</td><td>CSJ Conformer</td><td>76.46%</td><td>0.03808</td><td>9</td><td>9</td></tr>
<tr><td>Saliency</td><td>60%</td><td>LaboroTV Conformer</td><td>72.93%</td><td>0.03950</td><td>8</td><td>8</td></tr>
<tr><td>Saliency</td><td>60%</td><td>Whisper large-v3</td><td>75.87%</td><td>0.03801</td><td>10</td><td>10</td></tr>
<tr><td>Saliency</td><td>75%</td><td>CSJ Transformer</td><td>64.03%</td><td>0.03971</td><td>10</td><td>10</td></tr>
<tr><td>Saliency</td><td>75%</td><td>CSJ Conformer</td><td>62.44%</td><td>0.04091</td><td>9</td><td>9</td></tr>
<tr><td>Saliency</td><td>75%</td><td>LaboroTV Conformer</td><td>61.63%</td><td>0.04044</td><td>8</td><td>8</td></tr>
<tr><td>Saliency</td><td>75%</td><td>Whisper large-v3</td><td>57.83%</td><td>0.04181</td><td>10</td><td>10</td></tr>
<tr><td>Saliency</td><td>90%</td><td>CSJ Transformer</td><td>44.26%</td><td>0.04265</td><td>10</td><td>10</td></tr>
<tr><td>Saliency</td><td>90%</td><td>CSJ Conformer</td><td>47.09%</td><td>0.04681</td><td>9</td><td>9</td></tr>
<tr><td>Saliency</td><td>90%</td><td>LaboroTV Conformer</td><td>46.51%</td><td>0.04186</td><td>8</td><td>8</td></tr>
<tr><td>Saliency</td><td>90%</td><td>Whisper large-v3</td><td>35.84%</td><td>0.04489</td><td>10</td><td>10</td></tr>
<tr><td>Input × Gradient</td><td>30%</td><td>CSJ Transformer</td><td>92.65%</td><td>0.03455</td><td>10</td><td>10</td></tr>
<tr><td>Input × Gradient</td><td>30%</td><td>CSJ Conformer</td><td>93.36%</td><td>0.03578</td><td>9</td><td>9</td></tr>
<tr><td>Input × Gradient</td><td>30%</td><td>LaboroTV Conformer</td><td>97.27%</td><td>0.03747</td><td>8</td><td>8</td></tr>
<tr><td>Input × Gradient</td><td>30%</td><td>Whisper large-v3</td><td>87.92%</td><td>0.03525</td><td>10</td><td>10</td></tr>
<tr><td>Input × Gradient</td><td>45%</td><td>CSJ Transformer</td><td>89.93%</td><td>0.03638</td><td>10</td><td>10</td></tr>
<tr><td>Input × Gradient</td><td>45%</td><td>CSJ Conformer</td><td>87.63%</td><td>0.03531</td><td>9</td><td>9</td></tr>
<tr><td>Input × Gradient</td><td>45%</td><td>LaboroTV Conformer</td><td>93.90%</td><td>0.03957</td><td>8</td><td>8</td></tr>
<tr><td>Input × Gradient</td><td>45%</td><td>Whisper large-v3</td><td>87.32%</td><td>0.03673</td><td>10</td><td>10</td></tr>
<tr><td>Input × Gradient</td><td>60%</td><td>CSJ Transformer</td><td>80.52%</td><td>0.03673</td><td>10</td><td>10</td></tr>
<tr><td>Input × Gradient</td><td>60%</td><td>CSJ Conformer</td><td>82.61%</td><td>0.03839</td><td>9</td><td>9</td></tr>
<tr><td>Input × Gradient</td><td>60%</td><td>LaboroTV Conformer</td><td>91.78%</td><td>0.04113</td><td>8</td><td>8</td></tr>
<tr><td>Input × Gradient</td><td>60%</td><td>Whisper large-v3</td><td>70.15%</td><td>0.03933</td><td>10</td><td>10</td></tr>
<tr><td>Input × Gradient</td><td>75%</td><td>CSJ Transformer</td><td>69.94%</td><td>0.03955</td><td>10</td><td>10</td></tr>
<tr><td>Input × Gradient</td><td>75%</td><td>CSJ Conformer</td><td>75.13%</td><td>0.04234</td><td>9</td><td>9</td></tr>
<tr><td>Input × Gradient</td><td>75%</td><td>LaboroTV Conformer</td><td>74.05%</td><td>0.04395</td><td>8</td><td>8</td></tr>
<tr><td>Input × Gradient</td><td>75%</td><td>Whisper large-v3</td><td>61.87%</td><td>0.04179</td><td>10</td><td>10</td></tr>
<tr><td>Input × Gradient</td><td>90%</td><td>CSJ Transformer</td><td>48.10%</td><td>0.04396</td><td>10</td><td>10</td></tr>
<tr><td>Input × Gradient</td><td>90%</td><td>CSJ Conformer</td><td>53.70%</td><td>0.04615</td><td>9</td><td>9</td></tr>
<tr><td>Input × Gradient</td><td>90%</td><td>LaboroTV Conformer</td><td>59.44%</td><td>0.04462</td><td>8</td><td>8</td></tr>
<tr><td>Input × Gradient</td><td>90%</td><td>Whisper large-v3</td><td>39.09%</td><td>0.04484</td><td>10</td><td>10</td></tr>
<tr><td>SmoothGrad</td><td>30%</td><td>CSJ Transformer</td><td>92.19%</td><td>0.03274</td><td>10</td><td>10</td></tr>
<tr><td>SmoothGrad</td><td>30%</td><td>CSJ Conformer</td><td>90.62%</td><td>0.03389</td><td>9</td><td>9</td></tr>
<tr><td>SmoothGrad</td><td>30%</td><td>LaboroTV Conformer</td><td>91.83%</td><td>0.03762</td><td>8</td><td>8</td></tr>
<tr><td>SmoothGrad</td><td>30%</td><td>Whisper large-v3</td><td>96.18%</td><td>0.03564</td><td>10</td><td>10</td></tr>
<tr><td>SmoothGrad</td><td>45%</td><td>CSJ Transformer</td><td>79.53%</td><td>0.03510</td><td>10</td><td>10</td></tr>
<tr><td>SmoothGrad</td><td>45%</td><td>CSJ Conformer</td><td>87.40%</td><td>0.03741</td><td>9</td><td>9</td></tr>
<tr><td>SmoothGrad</td><td>45%</td><td>LaboroTV Conformer</td><td>87.99%</td><td>0.03813</td><td>8</td><td>8</td></tr>
<tr><td>SmoothGrad</td><td>45%</td><td>Whisper large-v3</td><td>84.11%</td><td>0.03743</td><td>10</td><td>10</td></tr>
<tr><td>SmoothGrad</td><td>60%</td><td>CSJ Transformer</td><td>68.45%</td><td>0.03561</td><td>10</td><td>10</td></tr>
<tr><td>SmoothGrad</td><td>60%</td><td>CSJ Conformer</td><td>76.28%</td><td>0.03761</td><td>9</td><td>9</td></tr>
<tr><td>SmoothGrad</td><td>60%</td><td>LaboroTV Conformer</td><td>84.36%</td><td>0.03868</td><td>8</td><td>8</td></tr>
<tr><td>SmoothGrad</td><td>60%</td><td>Whisper large-v3</td><td>71.07%</td><td>0.03878</td><td>10</td><td>10</td></tr>
<tr><td>SmoothGrad</td><td>75%</td><td>CSJ Transformer</td><td>64.88%</td><td>0.03992</td><td>10</td><td>10</td></tr>
<tr><td>SmoothGrad</td><td>75%</td><td>CSJ Conformer</td><td>65.12%</td><td>0.04060</td><td>9</td><td>9</td></tr>
<tr><td>SmoothGrad</td><td>75%</td><td>LaboroTV Conformer</td><td>69.06%</td><td>0.03893</td><td>8</td><td>8</td></tr>
<tr><td>SmoothGrad</td><td>75%</td><td>Whisper large-v3</td><td>57.80%</td><td>0.04168</td><td>10</td><td>10</td></tr>
<tr><td>SmoothGrad</td><td>90%</td><td>CSJ Transformer</td><td>42.43%</td><td>0.04178</td><td>10</td><td>10</td></tr>
<tr><td>SmoothGrad</td><td>90%</td><td>CSJ Conformer</td><td>45.95%</td><td>0.04520</td><td>9</td><td>9</td></tr>
<tr><td>SmoothGrad</td><td>90%</td><td>LaboroTV Conformer</td><td>44.82%</td><td>0.04117</td><td>8</td><td>8</td></tr>
<tr><td>SmoothGrad</td><td>90%</td><td>Whisper large-v3</td><td>35.84%</td><td>0.04503</td><td>10</td><td>10</td></tr>
<tr><td>Grad-CAM</td><td>30%</td><td>CSJ Transformer</td><td>95.63%</td><td>0.03542</td><td>10</td><td>10</td></tr>
<tr><td>Grad-CAM</td><td>30%</td><td>CSJ Conformer</td><td>90.14%</td><td>0.03676</td><td>8</td><td>8</td></tr>
<tr><td>Grad-CAM</td><td>30%</td><td>LaboroTV Conformer</td><td>95.23%</td><td>0.03728</td><td>7</td><td>7</td></tr>
<tr><td>Grad-CAM</td><td>30%</td><td>Whisper large-v3</td><td>95.64%</td><td>0.03387</td><td>10</td><td>10</td></tr>
<tr><td>Grad-CAM</td><td>45%</td><td>CSJ Transformer</td><td>89.68%</td><td>0.03701</td><td>10</td><td>10</td></tr>
<tr><td>Grad-CAM</td><td>45%</td><td>CSJ Conformer</td><td>85.95%</td><td>0.03898</td><td>8</td><td>8</td></tr>
<tr><td>Grad-CAM</td><td>45%</td><td>LaboroTV Conformer</td><td>88.63%</td><td>0.03820</td><td>7</td><td>7</td></tr>
<tr><td>Grad-CAM</td><td>45%</td><td>Whisper large-v3</td><td>81.90%</td><td>0.03518</td><td>10</td><td>10</td></tr>
<tr><td>Grad-CAM</td><td>60%</td><td>CSJ Transformer</td><td>81.64%</td><td>0.03899</td><td>10</td><td>10</td></tr>
<tr><td>Grad-CAM</td><td>60%</td><td>CSJ Conformer</td><td>77.96%</td><td>0.04026</td><td>8</td><td>8</td></tr>
<tr><td>Grad-CAM</td><td>60%</td><td>LaboroTV Conformer</td><td>82.83%</td><td>0.03847</td><td>7</td><td>7</td></tr>
<tr><td>Grad-CAM</td><td>60%</td><td>Whisper large-v3</td><td>69.52%</td><td>0.03664</td><td>10</td><td>10</td></tr>
<tr><td>Grad-CAM</td><td>75%</td><td>CSJ Transformer</td><td>54.73%</td><td>0.04278</td><td>10</td><td>10</td></tr>
<tr><td>Grad-CAM</td><td>75%</td><td>CSJ Conformer</td><td>57.97%</td><td>0.04377</td><td>8</td><td>8</td></tr>
<tr><td>Grad-CAM</td><td>75%</td><td>LaboroTV Conformer</td><td>60.59%</td><td>0.04239</td><td>7</td><td>7</td></tr>
<tr><td>Grad-CAM</td><td>75%</td><td>Whisper large-v3</td><td>57.92%</td><td>0.04077</td><td>10</td><td>10</td></tr>
<tr><td>Grad-CAM</td><td>90%</td><td>CSJ Transformer</td><td>50.08%</td><td>0.04458</td><td>10</td><td>10</td></tr>
<tr><td>Grad-CAM</td><td>90%</td><td>CSJ Conformer</td><td>47.72%</td><td>0.04539</td><td>8</td><td>8</td></tr>
<tr><td>Grad-CAM</td><td>90%</td><td>LaboroTV Conformer</td><td>47.69%</td><td>0.04351</td><td>7</td><td>7</td></tr>
<tr><td>Grad-CAM</td><td>90%</td><td>Whisper large-v3</td><td>43.67%</td><td>0.04379</td><td>10</td><td>10</td></tr>
<tr><td>Attention Rollout</td><td>30%</td><td>CSJ Transformer</td><td>86.51%</td><td>0.03565</td><td>10</td><td>10</td></tr>
<tr><td>Attention Rollout</td><td>30%</td><td>CSJ Conformer</td><td>90.57%</td><td>0.03620</td><td>9</td><td>9</td></tr>
<tr><td>Attention Rollout</td><td>30%</td><td>LaboroTV Conformer</td><td>88.60%</td><td>0.03172</td><td>8</td><td>8</td></tr>
<tr><td>Attention Rollout</td><td>30%</td><td>Whisper large-v3</td><td>88.43%</td><td>0.03433</td><td>10</td><td>10</td></tr>
<tr><td>Attention Rollout</td><td>45%</td><td>CSJ Transformer</td><td>84.48%</td><td>0.03807</td><td>10</td><td>10</td></tr>
<tr><td>Attention Rollout</td><td>45%</td><td>CSJ Conformer</td><td>86.22%</td><td>0.03804</td><td>9</td><td>9</td></tr>
<tr><td>Attention Rollout</td><td>45%</td><td>LaboroTV Conformer</td><td>85.77%</td><td>0.03260</td><td>8</td><td>8</td></tr>
<tr><td>Attention Rollout</td><td>45%</td><td>Whisper large-v3</td><td>79.41%</td><td>0.03616</td><td>10</td><td>10</td></tr>
<tr><td>Attention Rollout</td><td>60%</td><td>CSJ Transformer</td><td>74.21%</td><td>0.03866</td><td>10</td><td>10</td></tr>
<tr><td>Attention Rollout</td><td>60%</td><td>CSJ Conformer</td><td>83.78%</td><td>0.04047</td><td>9</td><td>9</td></tr>
<tr><td>Attention Rollout</td><td>60%</td><td>LaboroTV Conformer</td><td>78.97%</td><td>0.03412</td><td>8</td><td>8</td></tr>
<tr><td>Attention Rollout</td><td>60%</td><td>Whisper large-v3</td><td>73.30%</td><td>0.03754</td><td>10</td><td>10</td></tr>
<tr><td>Attention Rollout</td><td>75%</td><td>CSJ Transformer</td><td>60.94%</td><td>0.04090</td><td>10</td><td>10</td></tr>
<tr><td>Attention Rollout</td><td>75%</td><td>CSJ Conformer</td><td>53.27%</td><td>0.04359</td><td>9</td><td>9</td></tr>
<tr><td>Attention Rollout</td><td>75%</td><td>LaboroTV Conformer</td><td>53.67%</td><td>0.03811</td><td>8</td><td>8</td></tr>
<tr><td>Attention Rollout</td><td>75%</td><td>Whisper large-v3</td><td>54.12%</td><td>0.04013</td><td>10</td><td>10</td></tr>
<tr><td>Attention Rollout</td><td>90%</td><td>CSJ Transformer</td><td>37.82%</td><td>0.04310</td><td>10</td><td>10</td></tr>
<tr><td>Attention Rollout</td><td>90%</td><td>CSJ Conformer</td><td>38.16%</td><td>0.04665</td><td>9</td><td>9</td></tr>
<tr><td>Attention Rollout</td><td>90%</td><td>LaboroTV Conformer</td><td>38.72%</td><td>0.04036</td><td>8</td><td>8</td></tr>
<tr><td>Attention Rollout</td><td>90%</td><td>Whisper large-v3</td><td>36.54%</td><td>0.04264</td><td>10</td><td>10</td></tr>
</tbody></table></div>

</details>

## 採用設定を別の発話に適用した本実験

ΔCERはパーセントポイント単位で、負の値は文字誤り率の低下を表します。括弧の n は有効発話数です。

| 手法 | 追加① 絶対IG比 ΔCER (pp) | 追加② 開発選定条件 | 選定共通発話 | 追加② 混合音比 ΔCER (pp) |
| --- | --- | --- | --- | --- |
| 絶対IG | +0.000 [+0.000, +0.000] (n=48) | LaboroTV Conformer / +0 dB | 2 | -0.130 [-3.186, +2.992] (n=29) |
| 正IG | +8.900 [+6.174, +12.029] (n=48) | LaboroTV Conformer / +10 dB | 2 | +2.810 [+0.688, +5.401] (n=60) |
| Occlusion | +9.859 [+7.110, +12.851] (n=48) | CSJ Conformer / +0 dB | 2 | +12.826 [+9.154, +16.283] (n=50) |
| Permutation SHAP | +6.980 [+4.255, +9.805] (n=48) | LaboroTV Conformer / +10 dB | 2 | +4.274 [+2.447, +6.439] (n=60) |
| LIME | +7.943 [+5.308, +10.781] (n=48) | CSJ Conformer / +10 dB | 2 | +6.754 [+4.308, +9.446] (n=59) |
| Saliency | +9.515 [+6.229, +12.715] (n=48) | LaboroTV Conformer / +0 dB | 2 | +12.339 [+9.327, +15.633] (n=29) |
| Input × Gradient | +16.623 [+13.112, +20.314] (n=48) | CSJ Transformer / -5 dB | 2 | +16.317 [+12.286, +20.522] (n=60) |
| SmoothGrad | +9.116 [+6.081, +12.869] (n=48) | LaboroTV Conformer / +10 dB | 2 | +8.336 [+5.936, +10.680] (n=60) |
| Grad-CAM | +10.302 [+7.264, +13.598] (n=44) | CSJ Conformer / -5 dB | 1 | +7.954 [+3.875, +11.614] (n=23) |
| Attention Rollout | +5.615 [+2.970, +8.049] (n=48) | CSJ Conformer / +0 dB | 2 | +9.085 [+5.114, +12.891] (n=50) |

### 追加① 生成ASR別の集計

| 生成ASR | 手法 | Reazon CER | 混合音CER | 波形MAE | ΔSI-SDR (dB) | CER有効 | 波形有効 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CSJ Transformer | 絶対IG | 31.53% | 31.30% | 0.03430 | -0.006 | 60 | 60 |
| CSJ Transformer | 正IG | 40.17% | 31.30% | 0.02819 | -1.395 | 60 | 60 |
| CSJ Transformer | Occlusion | 39.36% | 31.30% | 0.03861 | 0.133 | 60 | 60 |
| CSJ Transformer | Permutation SHAP | 38.17% | 31.30% | 0.03851 | 0.468 | 60 | 60 |
| CSJ Transformer | LIME | 38.64% | 31.30% | 0.03840 | 0.439 | 60 | 60 |
| CSJ Transformer | Saliency | 43.22% | 31.30% | 0.03825 | -0.401 | 60 | 60 |
| CSJ Transformer | Input × Gradient | 50.83% | 31.30% | 0.03922 | -2.453 | 60 | 60 |
| CSJ Transformer | SmoothGrad | 43.48% | 31.30% | 0.03789 | -0.048 | 60 | 60 |
| CSJ Transformer | Grad-CAM | 40.02% | 31.40% | 0.03761 | -1.199 | 56 | 56 |
| CSJ Transformer | Attention Rollout | 36.77% | 31.30% | 0.03880 | -0.724 | 60 | 60 |
| CSJ Transformer | 全保持NNLS | 29.92% | 31.30% | 0.04074 | 0.194 | 60 | 60 |
| CSJ Transformer | 絶対IG同面積 Energy | 32.03% | 31.30% | 0.03896 | 0.569 | 60 | 60 |
| CSJ Transformer | 絶対IG同面積 Random | 36.60% | 31.30% | 0.03446 | -1.229 | 60 | 60 |
| CSJ Transformer | 正IG同面積 Energy | 38.04% | 31.30% | 0.03279 | 2.128 | 60 | 60 |
| CSJ Transformer | 正IG同面積 Random | 54.60% | 31.30% | 0.03167 | -4.256 | 60 | 60 |
| CSJ Conformer | 絶対IG | 29.67% | 30.35% | 0.03227 | 0.136 | 54 | 54 |
| CSJ Conformer | 正IG | 43.05% | 30.35% | 0.02706 | -1.284 | 54 | 54 |
| CSJ Conformer | Occlusion | 40.56% | 30.35% | 0.03691 | -0.346 | 54 | 54 |
| CSJ Conformer | Permutation SHAP | 38.00% | 30.35% | 0.03566 | 0.522 | 54 | 54 |
| CSJ Conformer | LIME | 39.94% | 30.35% | 0.03588 | 0.355 | 54 | 54 |
| CSJ Conformer | Saliency | 37.79% | 30.35% | 0.03588 | -0.636 | 54 | 54 |
| CSJ Conformer | Input × Gradient | 46.99% | 30.35% | 0.03698 | -2.591 | 54 | 54 |
| CSJ Conformer | SmoothGrad | 39.87% | 30.35% | 0.03563 | -0.463 | 54 | 54 |
| CSJ Conformer | Grad-CAM | 37.97% | 28.86% | 0.03578 | -0.981 | 52 | 52 |
| CSJ Conformer | Attention Rollout | 36.19% | 30.35% | 0.03615 | -0.699 | 54 | 54 |
| CSJ Conformer | 全保持NNLS | 29.30% | 30.35% | 0.03800 | 0.178 | 54 | 54 |
| CSJ Conformer | 絶対IG同面積 Energy | 30.52% | 30.35% | 0.03641 | 0.533 | 54 | 54 |
| CSJ Conformer | 絶対IG同面積 Random | 34.73% | 30.35% | 0.03301 | -1.371 | 54 | 54 |
| CSJ Conformer | 正IG同面積 Energy | 35.78% | 30.35% | 0.03026 | 2.123 | 54 | 54 |
| CSJ Conformer | 正IG同面積 Random | 52.78% | 30.35% | 0.03099 | -4.554 | 54 | 54 |
| LaboroTV Conformer | 絶対IG | 26.69% | 27.82% | 0.03089 | 1.173 | 52 | 52 |
| LaboroTV Conformer | 正IG | 31.15% | 27.82% | 0.02448 | 0.376 | 52 | 52 |
| LaboroTV Conformer | Occlusion | 39.96% | 27.82% | 0.03898 | -0.164 | 52 | 52 |
| LaboroTV Conformer | Permutation SHAP | 34.58% | 27.82% | 0.03799 | 0.399 | 52 | 52 |
| LaboroTV Conformer | LIME | 35.92% | 27.82% | 0.03806 | 0.094 | 52 | 52 |
| LaboroTV Conformer | Saliency | 38.79% | 27.82% | 0.03796 | -0.035 | 52 | 52 |
| LaboroTV Conformer | Input × Gradient | 47.18% | 27.82% | 0.03925 | -3.092 | 52 | 52 |
| LaboroTV Conformer | SmoothGrad | 36.79% | 27.82% | 0.03791 | 0.029 | 52 | 52 |
| LaboroTV Conformer | Grad-CAM | 40.56% | 27.82% | 0.03847 | -1.447 | 52 | 52 |
| LaboroTV Conformer | Attention Rollout | 33.43% | 27.82% | 0.03692 | -0.453 | 52 | 52 |
| LaboroTV Conformer | 全保持NNLS | 26.96% | 27.82% | 0.03972 | 0.188 | 52 | 52 |
| LaboroTV Conformer | 絶対IG同面積 Energy | 30.08% | 27.82% | 0.03794 | 0.591 | 52 | 52 |
| LaboroTV Conformer | 絶対IG同面積 Random | 33.46% | 27.82% | 0.03373 | -1.617 | 52 | 52 |
| LaboroTV Conformer | 正IG同面積 Energy | 37.29% | 27.82% | 0.03247 | 2.012 | 52 | 52 |
| LaboroTV Conformer | 正IG同面積 Random | 53.55% | 27.82% | 0.03152 | -4.781 | 52 | 52 |
| Whisper large-v3 | 絶対IG | 29.84% | 31.30% | 0.03533 | 0.894 | 60 | 60 |
| Whisper large-v3 | 正IG | 37.48% | 31.30% | 0.02827 | -0.181 | 60 | 60 |
| Whisper large-v3 | Occlusion | 39.86% | 31.30% | 0.03902 | -0.004 | 60 | 60 |
| Whisper large-v3 | Permutation SHAP | 38.25% | 31.30% | 0.03849 | 0.484 | 60 | 60 |
| Whisper large-v3 | LIME | 38.02% | 31.30% | 0.03854 | 0.301 | 60 | 60 |
| Whisper large-v3 | Saliency | 37.01% | 31.30% | 0.03969 | -0.009 | 60 | 60 |
| Whisper large-v3 | Input × Gradient | 38.66% | 31.30% | 0.03931 | 0.343 | 60 | 60 |
| Whisper large-v3 | SmoothGrad | 37.54% | 31.30% | 0.03950 | 0.025 | 60 | 60 |
| Whisper large-v3 | Grad-CAM | 41.14% | 31.83% | 0.03887 | -0.933 | 59 | 59 |
| Whisper large-v3 | Attention Rollout | 35.65% | 31.30% | 0.03771 | 0.138 | 60 | 60 |
| Whisper large-v3 | 全保持NNLS | 30.00% | 31.30% | 0.04041 | 0.282 | 60 | 60 |
| Whisper large-v3 | 絶対IG同面積 Energy | 33.37% | 31.30% | 0.03922 | 0.534 | 60 | 60 |
| Whisper large-v3 | 絶対IG同面積 Random | 35.20% | 31.30% | 0.03541 | -1.192 | 60 | 60 |
| Whisper large-v3 | 正IG同面積 Energy | 37.60% | 31.30% | 0.03342 | 1.909 | 60 | 60 |
| Whisper large-v3 | 正IG同面積 Random | 55.04% | 31.30% | 0.03209 | -4.298 | 60 | 60 |

### 追加② 雑音・SNR・評価器別

<details>
<summary>絶対IG ／ 評価器 CSJ Transformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+7.482 [+3.239, +11.737] (n=60)</td><td>+13.264 [+9.113, +17.827] (n=60)</td><td>+6.591 [+3.527, +9.934] (n=60)</td><td>+15.147 [+10.027, +20.304] (n=60)</td><td>+6.465 [+3.479, +9.402] (n=60)</td><td>+0.651 [-0.490, +1.824] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+9.972 [+5.114, +15.202] (n=47)</td><td>+13.494 [+9.210, +17.757] (n=53)</td><td>+6.483 [+3.925, +9.044] (n=59)</td><td>+13.386 [+6.466, +20.521] (n=42)</td><td>+4.551 [+2.269, +6.932] (n=56)</td><td>+1.029 [-0.139, +2.273] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+6.274 [+2.053, +10.662] (n=51)</td><td>+14.991 [+9.170, +20.240] (n=29)</td><td>+5.170 [+2.214, +8.121] (n=60)</td><td>+19.425 [+13.463, +26.326] (n=46)</td><td>+7.114 [+3.533, +10.713] (n=60)</td><td>-0.541 [-2.368, +1.387] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+29.915 [+23.696, +35.973] (n=60)</td><td>+54.081 [+46.757, +61.786] (n=60)</td><td>+41.386 [+35.867, +47.190] (n=60)</td><td>+50.364 [+42.825, +58.393] (n=60)</td><td>+34.834 [+29.760, +40.044] (n=60)</td><td>+8.444 [+5.194, +11.720] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>絶対IG ／ 評価器 CSJ Conformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>-4.514 [-7.504, -1.937] (n=60)</td><td>-4.002 [-7.904, -0.252] (n=60)</td><td>+1.290 [-2.270, +4.867] (n=60)</td><td>-4.612 [-11.278, +1.855] (n=60)</td><td>-7.981 [-12.628, -3.357] (n=60)</td><td>-2.700 [-4.116, -1.319] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>-4.816 [-7.734, -2.099] (n=47)</td><td>+0.330 [-3.698, +4.390] (n=53)</td><td>-3.919 [-6.874, -1.044] (n=59)</td><td>-6.679 [-17.091, +4.038] (n=42)</td><td>-13.801 [-18.612, -9.195] (n=56)</td><td>-2.755 [-4.730, -0.852] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>-1.633 [-4.979, +1.514] (n=51)</td><td>-3.582 [-7.371, +0.536] (n=29)</td><td>-6.703 [-9.927, -3.501] (n=60)</td><td>-18.724 [-25.742, -12.067] (n=46)</td><td>-7.779 [-13.140, -2.615] (n=60)</td><td>-3.178 [-4.835, -1.564] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>-4.114 [-7.069, -1.522] (n=60)</td><td>-9.053 [-13.848, -4.482] (n=60)</td><td>+24.402 [+18.188, +30.568] (n=60)</td><td>-14.709 [-20.876, -8.746] (n=60)</td><td>+13.182 [+5.079, +21.129] (n=60)</td><td>+5.952 [+3.099, +8.913] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>絶対IG ／ 評価器 LaboroTV Conformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+0.000 [+0.000, +0.000] (n=60)</td><td>-0.681 [-4.726, +2.622] (n=60)</td><td>+1.112 [-0.279, +2.688] (n=60)</td><td>-23.590 [-32.216, -15.156] (n=60)</td><td>+0.432 [-2.275, +2.638] (n=60)</td><td>+0.413 [+0.019, +0.853] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+0.000 [+0.000, +0.000] (n=47)</td><td>+1.569 [-1.310, +4.726] (n=53)</td><td>+1.217 [-0.535, +3.386] (n=59)</td><td>-20.423 [-29.657, -11.661] (n=42)</td><td>-0.222 [-3.027, +1.884] (n=56)</td><td>+0.466 [-0.027, +1.201] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+0.000 [+0.000, +0.000] (n=51)</td><td>-1.577 [-5.714, +3.618] (n=29)</td><td>+1.905 [-0.244, +4.863] (n=60)</td><td>-14.068 [-22.716, -6.278] (n=46)</td><td>+1.053 [-1.684, +3.370] (n=60)</td><td>+0.231 [-1.007, +1.303] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+0.000 [+0.000, +0.000] (n=60)</td><td>-15.781 [-21.927, -9.982] (n=60)</td><td>+4.582 [+2.498, +6.963] (n=60)</td><td>-21.231 [-30.153, -12.614] (n=60)</td><td>+2.434 [-0.045, +4.870] (n=60)</td><td>+0.491 [-0.453, +1.451] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>絶対IG ／ 評価器 Whisper large-v3</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+13.573 [+9.271, +18.294] (n=60)</td><td>+9.519 [+5.824, +13.914] (n=60)</td><td>+1.058 [+0.084, +2.247] (n=60)</td><td>+7.749 [+5.078, +10.633] (n=60)</td><td>+0.936 [-0.370, +2.532] (n=60)</td><td>+0.560 [-0.325, +1.582] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+15.862 [+10.088, +21.762] (n=47)</td><td>+7.159 [+4.212, +10.422] (n=53)</td><td>+1.823 [+0.493, +3.454] (n=59)</td><td>+5.161 [+2.097, +8.518] (n=42)</td><td>+1.132 [+0.175, +2.186] (n=56)</td><td>+1.244 [+0.219, +2.454] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+6.446 [+1.979, +11.171] (n=51)</td><td>+7.987 [+3.633, +13.618] (n=29)</td><td>+0.514 [-0.568, +1.808] (n=60)</td><td>+2.015 [-0.177, +4.442] (n=46)</td><td>+1.795 [+0.258, +3.474] (n=60)</td><td>+0.548 [-0.196, +1.365] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+9.341 [+5.198, +13.791] (n=60)</td><td>+5.963 [+3.462, +8.796] (n=60)</td><td>+0.836 [+0.019, +1.857] (n=60)</td><td>+5.538 [+2.227, +9.208] (n=60)</td><td>+1.384 [+0.265, +2.667] (n=60)</td><td>+0.253 [-0.536, +1.143] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>絶対IG ／ 評価器 Reazon</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+0.426 [-3.018, +3.952] (n=60)</td><td>+0.165 [-3.481, +3.848] (n=60)</td><td>+1.064 [-0.616, +2.799] (n=60)</td><td>+5.189 [+2.688, +7.672] (n=60)</td><td>+0.865 [-0.920, +2.458] (n=60)</td><td>-0.259 [-0.940, +0.416] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>-3.570 [-7.277, +0.250] (n=47)</td><td>+1.244 [-2.014, +4.529] (n=53)</td><td>+1.484 [-0.171, +3.154] (n=59)</td><td>+6.582 [+3.428, +9.980] (n=42)</td><td>+1.501 [-0.347, +3.370] (n=56)</td><td>+0.054 [-0.788, +0.882] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>-7.103 [-10.487, -3.571] (n=51)</td><td>-0.109 [-3.874, +3.669] (n=29)</td><td>+0.993 [-0.637, +2.780] (n=60)</td><td>+0.566 [-2.064, +3.153] (n=46)</td><td>+0.586 [-1.219, +2.224] (n=60)</td><td>-0.667 [-1.423, +0.101] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>-2.654 [-5.823, +0.663] (n=60)</td><td>+1.573 [-2.011, +5.145] (n=60)</td><td>+1.540 [+0.169, +2.972] (n=60)</td><td>+2.567 [+0.176, +5.032] (n=60)</td><td>+1.731 [-0.643, +3.945] (n=60)</td><td>-0.402 [-1.106, +0.273] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>正IG ／ 評価器 CSJ Transformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+59.967 [+52.745, +67.410] (n=60)</td><td>+32.930 [+27.627, +38.546] (n=60)</td><td>+22.412 [+18.800, +26.281] (n=60)</td><td>+27.471 [+22.037, +33.158] (n=60)</td><td>+18.728 [+14.301, +23.241] (n=60)</td><td>+5.726 [+3.661, +8.135] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+61.028 [+52.822, +69.630] (n=47)</td><td>+70.137 [+61.440, +78.832] (n=53)</td><td>+16.302 [+11.368, +21.535] (n=59)</td><td>+55.039 [+45.306, +65.370] (n=42)</td><td>+19.542 [+14.832, +24.085] (n=56)</td><td>+5.185 [+2.253, +8.265] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+46.241 [+38.473, +54.363] (n=51)</td><td>+54.587 [+42.353, +68.677] (n=29)</td><td>+6.167 [+1.288, +11.531] (n=60)</td><td>+15.535 [+7.274, +23.912] (n=46)</td><td>+2.770 [-1.780, +7.228] (n=60)</td><td>-0.058 [-2.874, +2.875] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+64.154 [+56.318, +71.808] (n=60)</td><td>+96.348 [+87.349, +105.398] (n=60)</td><td>+125.996 [+117.263, +134.681] (n=60)</td><td>+82.731 [+73.871, +92.516] (n=60)</td><td>+96.457 [+88.665, +104.381] (n=60)</td><td>+72.181 [+63.380, +81.137] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>正IG ／ 評価器 CSJ Conformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+14.796 [+7.770, +21.889] (n=60)</td><td>-2.772 [-9.334, +5.083] (n=60)</td><td>+15.788 [+9.967, +21.515] (n=60)</td><td>-14.337 [-21.134, -7.726] (n=60)</td><td>+8.697 [+1.396, +15.904] (n=60)</td><td>+8.723 [+6.103, +11.586] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+37.345 [+27.742, +47.149] (n=47)</td><td>+1.440 [-3.793, +6.720] (n=53)</td><td>+7.481 [+3.128, +11.716] (n=59)</td><td>-14.515 [-22.333, -6.679] (n=42)</td><td>-1.023 [-6.244, +4.056] (n=56)</td><td>+4.982 [+2.760, +7.471] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+15.391 [+8.076, +23.723] (n=51)</td><td>+1.164 [-10.989, +12.861] (n=29)</td><td>-3.337 [-8.539, +1.921] (n=60)</td><td>-14.324 [-22.345, -5.704] (n=46)</td><td>+4.089 [-3.613, +12.287] (n=60)</td><td>+2.862 [+0.361, +5.456] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>-1.071 [-4.910, +3.079] (n=60)</td><td>-8.430 [-12.660, -4.390] (n=60)</td><td>+54.147 [+48.861, +59.274] (n=60)</td><td>-14.978 [-21.080, -8.925] (n=60)</td><td>+26.419 [+17.964, +35.384] (n=60)</td><td>+54.388 [+49.050, +59.685] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>正IG ／ 評価器 LaboroTV Conformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>-2.195 [-4.338, -0.519] (n=60)</td><td>-30.345 [-37.065, -23.685] (n=60)</td><td>+21.809 [+15.986, +28.413] (n=60)</td><td>-0.047 [-10.112, +10.283] (n=60)</td><td>+18.553 [+13.995, +23.718] (n=60)</td><td>+4.501 [+2.659, +6.415] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+0.000 [+0.000, +0.000] (n=47)</td><td>-1.681 [-5.735, +2.324] (n=53)</td><td>+17.265 [+12.476, +22.782] (n=59)</td><td>+6.239 [-5.131, +17.780] (n=42)</td><td>+11.479 [+7.484, +15.405] (n=56)</td><td>+2.615 [+1.264, +4.011] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>-0.269 [-0.807, +0.000] (n=51)</td><td>-12.726 [-20.882, -5.194] (n=29)</td><td>+4.226 [+2.586, +6.182] (n=60)</td><td>-3.903 [-9.840, +1.582] (n=46)</td><td>+3.030 [+1.581, +4.517] (n=60)</td><td>+1.702 [+0.359, +3.300] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>-3.303 [-6.000, -0.986] (n=60)</td><td>-5.725 [-9.857, -1.724] (n=60)</td><td>+22.379 [+17.206, +27.826] (n=60)</td><td>+11.176 [+1.196, +21.275] (n=60)</td><td>+23.420 [+18.604, +28.359] (n=60)</td><td>+5.827 [+3.253, +8.702] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>正IG ／ 評価器 Whisper large-v3</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+44.696 [+38.427, +50.946] (n=60)</td><td>+32.346 [+26.326, +38.377] (n=60)</td><td>+9.916 [+7.181, +12.813] (n=60)</td><td>+27.227 [+21.873, +32.731] (n=60)</td><td>+13.373 [+9.692, +17.297] (n=60)</td><td>+2.402 [+1.014, +3.941] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+55.400 [+48.427, +62.543] (n=46)</td><td>+42.412 [+35.926, +49.418] (n=53)</td><td>+8.882 [+5.933, +12.131] (n=59)</td><td>+32.074 [+24.269, +40.270] (n=42)</td><td>+7.827 [+5.016, +11.013] (n=56)</td><td>+1.931 [+0.790, +3.252] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+37.274 [+30.256, +44.351] (n=51)</td><td>+43.106 [+33.758, +52.757] (n=29)</td><td>+3.070 [+1.105, +5.211] (n=60)</td><td>+16.395 [+10.127, +23.321] (n=46)</td><td>+3.801 [+2.094, +5.644] (n=60)</td><td>+0.771 [-0.275, +1.907] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+33.295 [+26.344, +40.512] (n=59)</td><td>+21.092 [+15.557, +26.910] (n=60)</td><td>+5.404 [+3.332, +7.781] (n=60)</td><td>+7.679 [+4.899, +10.677] (n=60)</td><td>+5.352 [+3.631, +7.266] (n=60)</td><td>+2.401 [+1.059, +4.062] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>正IG ／ 評価器 Reazon</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+12.009 [+8.131, +16.175] (n=60)</td><td>+9.956 [+6.192, +13.664] (n=60)</td><td>+11.861 [+8.750, +15.134] (n=60)</td><td>+16.389 [+12.648, +20.050] (n=60)</td><td>+13.573 [+10.641, +16.465] (n=60)</td><td>+4.062 [+2.545, +5.760] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+13.923 [+10.033, +17.728] (n=47)</td><td>+21.710 [+17.685, +25.658] (n=53)</td><td>+12.248 [+9.599, +14.966] (n=59)</td><td>+21.069 [+15.977, +26.211] (n=42)</td><td>+7.162 [+4.146, +9.855] (n=56)</td><td>+3.739 [+1.996, +5.703] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+3.611 [-1.539, +8.755] (n=51)</td><td>+22.108 [+14.386, +30.455] (n=29)</td><td>+3.598 [+1.267, +6.385] (n=60)</td><td>+6.891 [-0.200, +14.440] (n=46)</td><td>+1.934 [-0.118, +3.924] (n=60)</td><td>+2.022 [+0.619, +3.605] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>-1.377 [-5.948, +3.099] (n=60)</td><td>+14.176 [+9.389, +19.048] (n=60)</td><td>+20.622 [+16.315, +25.174] (n=60)</td><td>+11.471 [+6.419, +16.230] (n=60)</td><td>+12.367 [+9.019, +15.871] (n=60)</td><td>+5.700 [+3.673, +7.749] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Occlusion ／ 評価器 CSJ Transformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>-4.089 [-7.715, -0.560] (n=60)</td><td>+25.183 [+20.564, +29.867] (n=60)</td><td>+52.715 [+47.721, +57.540] (n=60)</td><td>+25.252 [+19.235, +31.291] (n=60)</td><td>+33.969 [+29.209, +38.998] (n=60)</td><td>+29.234 [+25.493, +33.308] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>-3.309 [-7.440, +0.979] (n=47)</td><td>+25.709 [+19.718, +32.056] (n=53)</td><td>+55.470 [+50.758, +60.277] (n=59)</td><td>+23.671 [+16.413, +31.067] (n=42)</td><td>+32.426 [+28.519, +36.228] (n=56)</td><td>+29.829 [+26.654, +32.851] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>-5.338 [-9.579, -1.248] (n=51)</td><td>+27.504 [+20.679, +35.107] (n=29)</td><td>+45.080 [+39.992, +50.186] (n=60)</td><td>+29.697 [+23.552, +35.923] (n=46)</td><td>+33.686 [+29.153, +37.997] (n=60)</td><td>+32.565 [+29.200, +35.994] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>-3.950 [-7.803, -0.223] (n=60)</td><td>+24.428 [+19.945, +28.962] (n=60)</td><td>+48.797 [+44.159, +53.437] (n=60)</td><td>+26.040 [+20.912, +31.184] (n=60)</td><td>+36.337 [+31.510, +41.050] (n=60)</td><td>+26.160 [+22.670, +29.714] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Occlusion ／ 評価器 CSJ Conformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>-4.055 [-7.054, -1.468] (n=60)</td><td>-8.392 [-13.416, -3.717] (n=60)</td><td>+53.562 [+48.102, +58.508] (n=60)</td><td>-14.068 [-20.037, -8.128] (n=60)</td><td>+21.317 [+13.184, +29.187] (n=60)</td><td>+37.474 [+33.355, +41.792] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>-3.672 [-6.257, -1.367] (n=47)</td><td>-10.697 [-16.165, -5.655] (n=53)</td><td>+53.027 [+47.484, +58.046] (n=59)</td><td>-15.728 [-23.920, -7.938] (n=42)</td><td>+22.927 [+15.532, +29.933] (n=56)</td><td>+37.962 [+34.504, +41.780] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>-4.073 [-7.565, -1.067] (n=51)</td><td>-9.770 [-18.148, -2.528] (n=29)</td><td>+49.798 [+44.040, +55.136] (n=60)</td><td>-13.147 [-20.071, -6.348] (n=46)</td><td>+21.383 [+13.543, +28.916] (n=60)</td><td>+39.330 [+35.532, +43.326] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>-3.982 [-6.982, -1.279] (n=60)</td><td>-8.580 [-13.684, -3.872] (n=60)</td><td>+50.046 [+44.342, +55.042] (n=60)</td><td>-14.241 [-20.487, -8.147] (n=60)</td><td>+19.275 [+11.829, +26.281] (n=60)</td><td>+33.831 [+30.345, +37.537] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Occlusion ／ 評価器 LaboroTV Conformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+0.000 [+0.000, +0.000] (n=60)</td><td>+6.591 [+3.247, +10.634] (n=60)</td><td>+36.839 [+30.112, +43.951] (n=60)</td><td>+39.234 [+30.261, +48.847] (n=60)</td><td>+49.653 [+42.963, +56.467] (n=60)</td><td>+21.108 [+17.617, +24.596] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+0.000 [+0.000, +0.000] (n=47)</td><td>+6.830 [+3.253, +11.285] (n=53)</td><td>+42.554 [+36.363, +48.826] (n=59)</td><td>+40.272 [+29.359, +51.368] (n=42)</td><td>+44.053 [+36.659, +51.127] (n=56)</td><td>+26.208 [+21.902, +30.777] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+0.000 [+0.000, +0.000] (n=51)</td><td>+11.324 [+5.529, +18.594] (n=29)</td><td>+39.601 [+32.548, +46.527] (n=60)</td><td>+53.724 [+43.416, +63.539] (n=46)</td><td>+49.363 [+43.002, +55.883] (n=60)</td><td>+26.726 [+21.009, +32.632] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+0.188 [-0.116, +0.535] (n=60)</td><td>+6.768 [+3.532, +10.721] (n=60)</td><td>+40.655 [+34.226, +47.502] (n=60)</td><td>+40.170 [+31.123, +49.874] (n=60)</td><td>+56.243 [+49.337, +62.853] (n=60)</td><td>+23.109 [+18.245, +28.081] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Occlusion ／ 評価器 Whisper large-v3</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+10.652 [+7.073, +14.413] (n=60)</td><td>+5.127 [+2.086, +8.753] (n=60)</td><td>+2.010 [+0.621, +3.612] (n=60)</td><td>+5.223 [+2.879, +7.706] (n=60)</td><td>+4.177 [+1.657, +7.042] (n=60)</td><td>+2.289 [+0.950, +3.769] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+20.656 [+15.219, +26.182] (n=47)</td><td>+15.675 [+11.101, +20.781] (n=53)</td><td>+2.575 [+0.991, +4.317] (n=59)</td><td>+10.883 [+5.328, +16.834] (n=42)</td><td>+2.985 [+1.584, +4.510] (n=56)</td><td>+1.744 [+0.603, +3.136] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+16.817 [+11.302, +23.014] (n=50)</td><td>+12.739 [+8.153, +18.052] (n=29)</td><td>+1.421 [+0.300, +2.643] (n=60)</td><td>+5.343 [+2.131, +8.894] (n=45)</td><td>+2.021 [+0.370, +3.903] (n=60)</td><td>+1.417 [+0.046, +3.239] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+5.368 [+1.833, +9.016] (n=59)</td><td>+6.551 [+4.038, +9.303] (n=59)</td><td>+1.759 [+0.191, +3.502] (n=60)</td><td>+4.311 [+1.888, +7.067] (n=60)</td><td>+1.567 [+0.122, +3.074] (n=60)</td><td>+1.590 [+0.466, +2.943] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Occlusion ／ 評価器 Reazon</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+6.941 [+3.899, +10.014] (n=60)</td><td>+9.453 [+5.852, +12.977] (n=60)</td><td>+8.344 [+6.066, +10.694] (n=60)</td><td>+13.368 [+9.841, +17.108] (n=60)</td><td>+12.822 [+9.489, +15.973] (n=60)</td><td>+11.140 [+8.596, +13.883] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+10.155 [+6.697, +13.719] (n=47)</td><td>+14.981 [+10.808, +19.095] (n=53)</td><td>+7.242 [+4.739, +10.075] (n=59)</td><td>+13.729 [+9.772, +17.691] (n=42)</td><td>+11.949 [+8.719, +14.987] (n=56)</td><td>+8.830 [+6.455, +11.468] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+9.649 [+6.509, +13.069] (n=51)</td><td>+15.018 [+10.930, +19.335] (n=29)</td><td>+7.336 [+4.900, +9.937] (n=60)</td><td>+17.733 [+13.852, +21.604] (n=46)</td><td>+11.192 [+7.760, +14.598] (n=60)</td><td>+10.043 [+7.570, +12.599] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+8.509 [+5.278, +11.792] (n=60)</td><td>+8.278 [+4.700, +11.871] (n=60)</td><td>+8.942 [+6.514, +11.446] (n=60)</td><td>+13.758 [+10.694, +16.796] (n=60)</td><td>+9.972 [+6.929, +13.000] (n=60)</td><td>+8.209 [+5.685, +10.887] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Permutation SHAP ／ 評価器 CSJ Transformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>-4.025 [-7.833, -0.195] (n=60)</td><td>+30.007 [+24.346, +35.729] (n=60)</td><td>+48.946 [+44.349, +53.595] (n=60)</td><td>+21.198 [+15.580, +27.086] (n=60)</td><td>+26.730 [+22.377, +31.212] (n=60)</td><td>+15.245 [+11.965, +18.500] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>-2.667 [-6.226, +0.987] (n=47)</td><td>+27.769 [+22.647, +32.985] (n=53)</td><td>+51.230 [+46.807, +55.552] (n=59)</td><td>+21.984 [+14.631, +29.279] (n=42)</td><td>+26.480 [+21.352, +31.738] (n=56)</td><td>+15.058 [+11.469, +18.964] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>-3.674 [-7.973, +0.526] (n=51)</td><td>+29.937 [+23.909, +36.166] (n=29)</td><td>+47.749 [+43.902, +51.577] (n=60)</td><td>+22.855 [+17.415, +28.601] (n=46)</td><td>+20.837 [+16.464, +25.187] (n=60)</td><td>+10.163 [+7.082, +13.411] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>-4.095 [-7.789, -0.481] (n=60)</td><td>+24.661 [+19.543, +29.894] (n=60)</td><td>+43.132 [+38.634, +47.649] (n=60)</td><td>+21.427 [+16.155, +26.931] (n=60)</td><td>+21.941 [+17.957, +26.016] (n=60)</td><td>+14.333 [+10.929, +17.811] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Permutation SHAP ／ 評価器 CSJ Conformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>-4.475 [-7.438, -1.871] (n=60)</td><td>-8.163 [-13.176, -3.453] (n=60)</td><td>+51.121 [+45.141, +56.816] (n=60)</td><td>-13.821 [-19.849, -7.902] (n=60)</td><td>+15.347 [+7.830, +22.745] (n=60)</td><td>+22.289 [+18.344, +26.128] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>-3.287 [-5.825, -0.945] (n=47)</td><td>-9.854 [-15.343, -4.836] (n=53)</td><td>+52.655 [+47.880, +57.070] (n=59)</td><td>-15.874 [-23.646, -8.278] (n=42)</td><td>+17.246 [+9.848, +24.666] (n=56)</td><td>+22.715 [+18.370, +27.028] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>-3.927 [-7.503, -0.879] (n=51)</td><td>-9.546 [-17.937, -2.213] (n=29)</td><td>+52.402 [+47.525, +57.061] (n=60)</td><td>-14.944 [-21.834, -8.142] (n=46)</td><td>+10.391 [+3.544, +16.813] (n=60)</td><td>+17.144 [+13.634, +20.960] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>-4.089 [-7.010, -1.464] (n=60)</td><td>-8.272 [-13.375, -3.550] (n=60)</td><td>+50.679 [+45.845, +55.409] (n=60)</td><td>-15.045 [-20.965, -9.217] (n=60)</td><td>+15.089 [+7.997, +21.886] (n=60)</td><td>+21.428 [+17.755, +24.943] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Permutation SHAP ／ 評価器 LaboroTV Conformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+0.157 [+0.000, +0.406] (n=60)</td><td>+6.369 [+3.214, +10.307] (n=60)</td><td>+36.121 [+29.277, +43.013] (n=60)</td><td>+35.346 [+26.966, +44.046] (n=60)</td><td>+35.508 [+28.967, +42.311] (n=60)</td><td>+11.212 [+8.337, +14.350] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+0.000 [+0.000, +0.000] (n=47)</td><td>+6.265 [+2.691, +10.878] (n=53)</td><td>+36.142 [+29.556, +42.702] (n=59)</td><td>+34.710 [+24.240, +45.790] (n=42)</td><td>+31.198 [+24.188, +38.297] (n=56)</td><td>+7.781 [+5.130, +10.470] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+0.000 [+0.000, +0.000] (n=51)</td><td>+10.457 [+5.113, +16.971] (n=29)</td><td>+38.355 [+31.026, +45.839] (n=60)</td><td>+41.534 [+31.909, +51.457] (n=46)</td><td>+29.712 [+23.624, +36.073] (n=60)</td><td>+9.390 [+6.175, +12.965] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+0.195 [+0.000, +0.438] (n=60)</td><td>+6.567 [+3.383, +10.463] (n=60)</td><td>+36.308 [+30.276, +42.516] (n=60)</td><td>+36.847 [+27.994, +45.941] (n=60)</td><td>+36.002 [+29.172, +42.891] (n=60)</td><td>+12.493 [+8.643, +16.939] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Permutation SHAP ／ 評価器 Whisper large-v3</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+7.439 [+2.583, +12.609] (n=59)</td><td>+5.921 [+3.566, +8.640] (n=60)</td><td>-0.051 [-1.301, +1.022] (n=60)</td><td>+2.847 [+0.523, +5.325] (n=60)</td><td>+2.174 [+0.705, +3.787] (n=60)</td><td>+1.052 [+0.155, +2.179] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+9.389 [+5.295, +13.709] (n=47)</td><td>+5.851 [+3.013, +8.788] (n=53)</td><td>+1.468 [+0.055, +3.028] (n=59)</td><td>+4.812 [+1.572, +8.179] (n=42)</td><td>+0.661 [-0.302, +1.561] (n=56)</td><td>+0.751 [+0.109, +1.521] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+12.517 [+8.167, +17.579] (n=49)</td><td>+8.975 [+4.836, +13.354] (n=29)</td><td>+1.661 [+0.608, +2.903] (n=60)</td><td>+6.091 [+2.560, +10.197] (n=46)</td><td>+0.640 [-0.493, +1.875] (n=60)</td><td>+0.987 [-0.010, +2.188] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+14.424 [+10.076, +19.324] (n=60)</td><td>+4.102 [+2.166, +6.042] (n=59)</td><td>+0.153 [-0.857, +1.036] (n=60)</td><td>+2.704 [+0.881, +4.626] (n=60)</td><td>+0.647 [-0.590, +1.995] (n=60)</td><td>+0.532 [-0.143, +1.237] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Permutation SHAP ／ 評価器 Reazon</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+8.944 [+5.846, +12.223] (n=60)</td><td>+8.371 [+4.962, +11.746] (n=60)</td><td>+6.433 [+4.449, +8.499] (n=60)</td><td>+12.745 [+9.438, +15.941] (n=60)</td><td>+8.646 [+5.585, +11.602] (n=60)</td><td>+3.138 [+1.730, +4.670] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+8.189 [+4.122, +12.444] (n=47)</td><td>+9.041 [+3.845, +14.067] (n=53)</td><td>+7.242 [+5.090, +9.578] (n=59)</td><td>+15.813 [+11.545, +20.075] (n=42)</td><td>+6.360 [+3.647, +8.914] (n=56)</td><td>+3.079 [+1.470, +4.925] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+12.457 [+8.846, +16.288] (n=51)</td><td>+8.249 [+4.038, +12.906] (n=29)</td><td>+4.799 [+2.967, +6.861] (n=60)</td><td>+16.168 [+11.983, +20.500] (n=46)</td><td>+5.523 [+2.432, +8.299] (n=60)</td><td>+3.749 [+2.350, +5.213] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+6.949 [+4.077, +9.836] (n=60)</td><td>+7.356 [+3.684, +11.052] (n=60)</td><td>+4.551 [+2.802, +6.337] (n=60)</td><td>+12.885 [+9.928, +15.876] (n=60)</td><td>+7.389 [+4.997, +9.714] (n=60)</td><td>+2.782 [+1.312, +4.418] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>LIME ／ 評価器 CSJ Transformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>-4.520 [-8.285, -0.774] (n=60)</td><td>+26.530 [+21.980, +31.271] (n=60)</td><td>+48.461 [+43.720, +53.287] (n=60)</td><td>+21.948 [+16.022, +28.096] (n=60)</td><td>+25.572 [+21.176, +29.985] (n=60)</td><td>+21.027 [+17.748, +24.448] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>-3.007 [-7.095, +1.144] (n=47)</td><td>+25.631 [+20.055, +31.500] (n=53)</td><td>+48.663 [+44.217, +53.197] (n=59)</td><td>+23.135 [+15.952, +30.664] (n=42)</td><td>+30.530 [+25.757, +35.178] (n=56)</td><td>+23.672 [+19.992, +27.294] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>-4.175 [-8.236, -0.283] (n=51)</td><td>+29.034 [+23.692, +34.697] (n=29)</td><td>+48.391 [+42.925, +53.647] (n=60)</td><td>+23.272 [+17.897, +28.653] (n=46)</td><td>+26.090 [+21.324, +30.974] (n=60)</td><td>+18.664 [+14.713, +22.573] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>-4.252 [-8.029, -0.655] (n=60)</td><td>+25.864 [+21.222, +30.562] (n=60)</td><td>+49.638 [+44.479, +54.863] (n=60)</td><td>+23.302 [+18.640, +27.988] (n=60)</td><td>+29.274 [+24.914, +33.666] (n=60)</td><td>+21.502 [+17.732, +25.299] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>LIME ／ 評価器 CSJ Conformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>-3.526 [-6.608, -0.747] (n=60)</td><td>-8.871 [-13.790, -4.290] (n=60)</td><td>+49.091 [+44.007, +53.813] (n=60)</td><td>-15.446 [-21.479, -9.492] (n=60)</td><td>+19.581 [+11.631, +27.327] (n=60)</td><td>+28.668 [+25.181, +32.211] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>-3.560 [-6.098, -1.259] (n=47)</td><td>-9.897 [-15.307, -4.918] (n=53)</td><td>+50.380 [+45.151, +55.215] (n=59)</td><td>-13.895 [-21.355, -6.734] (n=42)</td><td>+22.009 [+14.567, +29.124] (n=56)</td><td>+34.134 [+29.941, +38.124] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>-3.988 [-7.536, -0.926] (n=51)</td><td>-9.550 [-17.897, -2.432] (n=29)</td><td>+49.808 [+44.625, +54.703] (n=60)</td><td>-16.061 [-23.488, -8.778] (n=46)</td><td>+17.987 [+10.140, +25.530] (n=60)</td><td>+29.058 [+25.230, +32.905] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>-4.042 [-6.999, -1.365] (n=60)</td><td>-7.839 [-12.921, -3.140] (n=60)</td><td>+50.270 [+44.225, +55.796] (n=60)</td><td>-15.398 [-21.387, -9.580] (n=60)</td><td>+20.178 [+12.351, +27.935] (n=60)</td><td>+31.695 [+26.800, +36.694] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>LIME ／ 評価器 LaboroTV Conformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+0.000 [+0.000, +0.000] (n=60)</td><td>+6.379 [+3.051, +10.382] (n=60)</td><td>+38.360 [+31.413, +45.427] (n=60)</td><td>+35.256 [+26.349, +44.526] (n=60)</td><td>+32.596 [+26.706, +39.127] (n=60)</td><td>+15.912 [+11.957, +19.974] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+0.000 [+0.000, +0.000] (n=47)</td><td>+6.815 [+3.241, +11.253] (n=53)</td><td>+37.700 [+30.942, +44.394] (n=59)</td><td>+38.754 [+27.791, +49.770] (n=42)</td><td>+41.404 [+33.884, +48.731] (n=56)</td><td>+15.778 [+12.142, +19.408] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+0.000 [+0.000, +0.000] (n=51)</td><td>+11.133 [+5.384, +18.366] (n=29)</td><td>+37.931 [+30.698, +45.483] (n=60)</td><td>+40.622 [+32.502, +48.777] (n=46)</td><td>+39.194 [+32.221, +46.419] (n=60)</td><td>+15.108 [+10.841, +19.643] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+0.171 [-0.126, +0.488] (n=60)</td><td>+6.498 [+3.207, +10.510] (n=60)</td><td>+40.821 [+34.485, +47.184] (n=60)</td><td>+38.593 [+29.735, +48.098] (n=60)</td><td>+45.027 [+37.966, +52.122] (n=60)</td><td>+16.759 [+13.249, +20.495] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>LIME ／ 評価器 Whisper large-v3</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+10.216 [+5.989, +14.517] (n=59)</td><td>+5.728 [+3.363, +8.259] (n=59)</td><td>+0.069 [-1.053, +1.008] (n=60)</td><td>+4.180 [+1.594, +6.826] (n=60)</td><td>+1.558 [+0.373, +2.919] (n=60)</td><td>+1.646 [+0.525, +2.938] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+9.880 [+4.983, +15.103] (n=47)</td><td>+9.370 [+6.112, +13.020] (n=53)</td><td>+1.685 [+0.320, +3.137] (n=59)</td><td>+5.435 [+2.190, +9.003] (n=42)</td><td>+0.492 [-0.774, +1.782] (n=56)</td><td>+2.037 [+0.869, +3.381] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+15.109 [+9.804, +20.835] (n=51)</td><td>+12.028 [+7.796, +16.398] (n=29)</td><td>+0.743 [-0.878, +2.530] (n=60)</td><td>+8.042 [+5.246, +11.173] (n=46)</td><td>+2.711 [+1.122, +4.463] (n=60)</td><td>+0.771 [-0.126, +1.866] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+8.394 [+4.951, +12.143] (n=60)</td><td>+5.841 [+3.403, +8.451] (n=60)</td><td>+1.597 [+0.076, +3.370] (n=60)</td><td>+4.606 [+2.516, +6.794] (n=60)</td><td>+0.985 [-0.332, +2.445] (n=60)</td><td>+1.198 [+0.331, +2.298] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>LIME ／ 評価器 Reazon</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+10.543 [+7.395, +13.989] (n=60)</td><td>+10.490 [+6.818, +14.266] (n=60)</td><td>+6.726 [+4.560, +9.055] (n=60)</td><td>+12.755 [+9.227, +16.152] (n=60)</td><td>+8.205 [+5.471, +11.059] (n=60)</td><td>+5.410 [+3.687, +7.337] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+8.449 [+5.217, +11.623] (n=47)</td><td>+9.800 [+5.957, +13.705] (n=53)</td><td>+8.826 [+6.352, +11.386] (n=59)</td><td>+17.088 [+12.749, +21.649] (n=42)</td><td>+10.234 [+7.286, +12.930] (n=56)</td><td>+5.047 [+3.004, +7.520] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+11.136 [+6.398, +15.984] (n=51)</td><td>+14.257 [+8.018, +20.829] (n=29)</td><td>+7.082 [+5.043, +9.238] (n=60)</td><td>+15.216 [+10.777, +19.723] (n=46)</td><td>+9.901 [+6.333, +13.457] (n=60)</td><td>+5.205 [+3.263, +7.335] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+8.101 [+5.157, +11.126] (n=60)</td><td>+6.500 [+3.273, +9.597] (n=60)</td><td>+9.156 [+6.754, +11.447] (n=60)</td><td>+12.518 [+9.493, +15.554] (n=60)</td><td>+8.020 [+4.882, +10.975] (n=60)</td><td>+5.678 [+3.284, +8.433] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Saliency ／ 評価器 CSJ Transformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>-3.855 [-7.768, -0.063] (n=60)</td><td>+25.110 [+20.431, +29.795] (n=60)</td><td>+38.625 [+34.464, +42.738] (n=60)</td><td>+20.066 [+14.832, +25.360] (n=60)</td><td>+27.237 [+23.113, +31.441] (n=60)</td><td>+22.883 [+19.367, +26.365] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>-3.511 [-7.380, +0.341] (n=47)</td><td>+18.211 [+13.140, +23.622] (n=53)</td><td>+29.845 [+24.212, +35.456] (n=59)</td><td>+13.177 [+6.522, +19.870] (n=42)</td><td>+21.171 [+16.616, +25.660] (n=56)</td><td>+20.557 [+17.677, +23.471] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>-6.308 [-10.727, -1.944] (n=51)</td><td>+22.455 [+14.372, +30.361] (n=29)</td><td>+32.819 [+27.342, +38.427] (n=60)</td><td>+23.847 [+18.326, +29.640] (n=46)</td><td>+23.245 [+19.649, +27.172] (n=60)</td><td>+23.837 [+19.845, +27.851] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>-4.187 [-7.981, -0.490] (n=60)</td><td>+22.335 [+17.406, +27.496] (n=60)</td><td>+46.073 [+41.090, +50.739] (n=60)</td><td>+26.530 [+20.609, +32.411] (n=60)</td><td>+35.506 [+31.047, +39.933] (n=60)</td><td>+29.024 [+25.357, +32.629] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Saliency ／ 評価器 CSJ Conformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>-4.050 [-7.061, -1.396] (n=60)</td><td>-7.981 [-13.073, -3.217] (n=60)</td><td>+46.736 [+40.770, +52.213] (n=60)</td><td>-15.535 [-21.392, -9.763] (n=60)</td><td>+10.093 [+2.959, +17.043] (n=60)</td><td>+28.200 [+23.739, +32.721] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>-3.522 [-6.206, -1.068] (n=47)</td><td>-10.182 [-15.496, -5.265] (n=53)</td><td>+35.625 [+30.778, +40.409] (n=59)</td><td>-18.995 [-26.351, -11.720] (n=42)</td><td>+10.014 [+3.032, +16.541] (n=56)</td><td>+24.066 [+20.832, +27.480] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>-3.946 [-7.504, -0.894] (n=51)</td><td>-9.973 [-18.395, -2.643] (n=29)</td><td>+38.454 [+32.327, +44.403] (n=60)</td><td>-14.681 [-21.464, -8.104] (n=46)</td><td>+15.787 [+8.644, +22.874] (n=60)</td><td>+28.770 [+24.520, +32.941] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>-3.697 [-6.757, -0.971] (n=60)</td><td>-7.989 [-13.108, -3.273] (n=60)</td><td>+46.918 [+41.800, +51.760] (n=60)</td><td>-14.703 [-20.888, -8.545] (n=60)</td><td>+23.411 [+15.288, +31.364] (n=60)</td><td>+43.226 [+39.759, +46.546] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Saliency ／ 評価器 LaboroTV Conformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+0.042 [+0.000, +0.125] (n=60)</td><td>+6.755 [+3.502, +10.690] (n=60)</td><td>+38.740 [+32.305, +45.229] (n=60)</td><td>+41.858 [+32.474, +51.798] (n=60)</td><td>+42.152 [+35.880, +48.509] (n=60)</td><td>+24.662 [+20.549, +28.759] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+0.000 [+0.000, +0.000] (n=47)</td><td>+6.441 [+2.906, +10.825] (n=53)</td><td>+37.717 [+30.506, +44.823] (n=59)</td><td>+31.812 [+21.967, +41.924] (n=42)</td><td>+39.564 [+32.603, +46.563] (n=56)</td><td>+24.138 [+19.981, +28.671] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+0.000 [+0.000, +0.000] (n=51)</td><td>+10.832 [+5.001, +18.040] (n=29)</td><td>+37.379 [+30.193, +44.748] (n=60)</td><td>+53.636 [+43.553, +63.227] (n=46)</td><td>+36.626 [+29.556, +43.682] (n=60)</td><td>+27.913 [+22.439, +33.879] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+0.387 [+0.088, +0.735] (n=60)</td><td>+6.727 [+3.508, +10.638] (n=60)</td><td>+52.335 [+45.099, +58.971] (n=60)</td><td>+42.002 [+32.740, +51.519] (n=60)</td><td>+58.938 [+51.164, +66.221] (n=60)</td><td>+25.764 [+19.530, +32.365] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Saliency ／ 評価器 Whisper large-v3</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+4.424 [+1.077, +7.902] (n=60)</td><td>+2.874 [+1.265, +4.483] (n=60)</td><td>+4.809 [+2.770, +6.920] (n=60)</td><td>+13.128 [+9.719, +16.652] (n=60)</td><td>+12.809 [+9.909, +15.826] (n=59)</td><td>+7.045 [+4.940, +9.289] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+7.320 [+3.223, +11.629] (n=47)</td><td>+7.983 [+5.509, +10.609] (n=53)</td><td>+5.419 [+3.662, +7.292] (n=59)</td><td>+12.220 [+7.380, +17.299] (n=41)</td><td>+8.611 [+6.676, +10.597] (n=54)</td><td>+6.857 [+4.728, +9.122] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+8.263 [+4.281, +12.282] (n=51)</td><td>+11.668 [+7.815, +15.460] (n=27)</td><td>+3.810 [+1.976, +5.760] (n=60)</td><td>+7.768 [+4.236, +12.044] (n=45)</td><td>+3.909 [+2.266, +5.681] (n=60)</td><td>+1.432 [+0.366, +2.646] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+10.781 [+7.007, +14.694] (n=60)</td><td>+9.470 [+6.531, +12.665] (n=60)</td><td>+3.095 [+0.830, +6.374] (n=60)</td><td>+5.721 [+3.052, +8.436] (n=59)</td><td>+1.381 [+0.006, +2.926] (n=60)</td><td>+0.494 [-0.028, +1.097] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Saliency ／ 評価器 Reazon</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+8.013 [+4.615, +11.508] (n=60)</td><td>+11.067 [+7.922, +14.197] (n=60)</td><td>+13.505 [+10.679, +16.418] (n=60)</td><td>+13.910 [+10.189, +17.611] (n=60)</td><td>+17.647 [+14.330, +20.824] (n=60)</td><td>+13.244 [+11.121, +15.358] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+8.331 [+4.668, +12.080] (n=47)</td><td>+6.911 [+3.334, +10.535] (n=53)</td><td>+10.919 [+8.348, +13.618] (n=59)</td><td>+12.686 [+8.773, +17.015] (n=42)</td><td>+14.037 [+10.276, +17.608] (n=56)</td><td>+13.042 [+10.578, +15.629] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+11.990 [+8.546, +15.606] (n=51)</td><td>+12.764 [+9.099, +16.483] (n=29)</td><td>+11.902 [+9.170, +14.725] (n=60)</td><td>+14.309 [+10.884, +17.870] (n=46)</td><td>+11.021 [+8.697, +13.453] (n=60)</td><td>+6.332 [+4.426, +8.287] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+6.337 [+3.498, +9.207] (n=60)</td><td>+9.967 [+6.745, +13.169] (n=60)</td><td>+6.382 [+4.267, +8.550] (n=60)</td><td>+8.807 [+5.671, +11.817] (n=60)</td><td>+5.946 [+3.275, +8.656] (n=60)</td><td>+2.737 [+1.597, +3.980] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Input × Gradient ／ 評価器 CSJ Transformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>-4.293 [-8.106, -0.498] (n=60)</td><td>+25.770 [+20.697, +30.709] (n=60)</td><td>+36.100 [+31.208, +40.863] (n=60)</td><td>+26.500 [+21.033, +31.953] (n=60)</td><td>+36.043 [+30.888, +40.836] (n=60)</td><td>+36.057 [+32.986, +39.247] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>-4.533 [-8.352, -0.829] (n=47)</td><td>+17.821 [+12.923, +23.105] (n=53)</td><td>+35.024 [+29.658, +40.318] (n=59)</td><td>+16.107 [+9.339, +22.726] (n=42)</td><td>+29.782 [+25.216, +34.207] (n=56)</td><td>+32.066 [+29.274, +34.878] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>-6.538 [-10.784, -2.233] (n=51)</td><td>+21.152 [+13.593, +28.805] (n=29)</td><td>+35.382 [+30.607, +40.142] (n=60)</td><td>+28.888 [+22.665, +35.428] (n=46)</td><td>+30.623 [+26.287, +35.162] (n=60)</td><td>+27.761 [+24.263, +31.248] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>-3.734 [-7.446, -0.165] (n=60)</td><td>+22.537 [+17.640, +27.673] (n=60)</td><td>+43.823 [+38.896, +48.624] (n=60)</td><td>+24.800 [+19.358, +30.487] (n=60)</td><td>+28.008 [+23.399, +32.783] (n=60)</td><td>+25.501 [+21.452, +29.605] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Input × Gradient ／ 評価器 CSJ Conformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>-4.148 [-7.225, -1.428] (n=60)</td><td>-7.934 [-13.043, -3.147] (n=60)</td><td>+37.373 [+32.097, +42.376] (n=60)</td><td>-15.218 [-21.169, -9.376] (n=60)</td><td>+21.574 [+13.668, +29.168] (n=60)</td><td>+41.920 [+37.699, +46.114] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>-3.481 [-6.180, -1.028] (n=47)</td><td>-10.363 [-15.763, -5.431] (n=53)</td><td>+37.185 [+32.434, +41.785] (n=59)</td><td>-17.815 [-25.947, -9.953] (n=42)</td><td>+19.685 [+12.088, +26.811] (n=56)</td><td>+37.174 [+33.999, +40.543] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>-4.067 [-7.608, -1.026] (n=51)</td><td>-10.082 [-18.290, -2.896] (n=29)</td><td>+34.220 [+29.577, +39.184] (n=60)</td><td>-15.670 [-22.829, -8.576] (n=46)</td><td>+17.840 [+9.894, +25.443] (n=60)</td><td>+33.221 [+29.552, +37.015] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>-3.634 [-6.734, -0.892] (n=60)</td><td>-8.308 [-13.367, -3.606] (n=60)</td><td>+47.941 [+43.146, +52.804] (n=60)</td><td>-14.907 [-20.924, -8.955] (n=60)</td><td>+22.866 [+15.266, +30.194] (n=60)</td><td>+37.921 [+34.219, +41.646] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Input × Gradient ／ 評価器 LaboroTV Conformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+0.042 [+0.000, +0.125] (n=60)</td><td>+6.517 [+3.258, +10.487] (n=60)</td><td>+44.908 [+39.044, +50.875] (n=60)</td><td>+43.846 [+34.203, +54.006] (n=60)</td><td>+65.908 [+59.759, +72.071] (n=60)</td><td>+46.873 [+41.797, +52.346] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+0.000 [+0.000, +0.000] (n=47)</td><td>+6.763 [+3.219, +11.210] (n=53)</td><td>+51.730 [+44.438, +59.080] (n=59)</td><td>+38.603 [+27.454, +49.985] (n=42)</td><td>+65.966 [+59.343, +72.224] (n=56)</td><td>+43.513 [+38.250, +48.715] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+0.000 [+0.000, +0.000] (n=51)</td><td>+11.420 [+5.558, +18.701] (n=29)</td><td>+51.954 [+44.219, +59.605] (n=60)</td><td>+55.495 [+45.154, +65.301] (n=46)</td><td>+65.327 [+58.254, +71.952] (n=60)</td><td>+37.179 [+31.374, +43.068] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+0.356 [+0.055, +0.701] (n=60)</td><td>+6.662 [+3.433, +10.560] (n=60)</td><td>+40.560 [+33.721, +47.508] (n=60)</td><td>+39.595 [+30.560, +48.717] (n=60)</td><td>+37.164 [+29.540, +44.743] (n=60)</td><td>+16.727 [+12.063, +21.889] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Input × Gradient ／ 評価器 Whisper large-v3</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+4.579 [+1.264, +7.928] (n=60)</td><td>+7.061 [+4.397, +9.888] (n=57)</td><td>+19.473 [+16.237, +22.898] (n=58)</td><td>+27.258 [+22.315, +32.572] (n=59)</td><td>+22.667 [+18.053, +27.207] (n=59)</td><td>+4.559 [+2.762, +6.563] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+8.751 [+4.519, +13.147] (n=47)</td><td>+14.335 [+10.504, +19.095] (n=50)</td><td>+17.034 [+13.234, +20.976] (n=57)</td><td>+29.068 [+23.900, +34.357] (n=40)</td><td>+20.292 [+15.993, +24.919] (n=52)</td><td>+6.442 [+3.580, +9.764] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+15.727 [+10.212, +21.219] (n=47)</td><td>+24.095 [+19.746, +28.529] (n=26)</td><td>+15.397 [+12.230, +18.784] (n=59)</td><td>+30.397 [+25.823, +35.253] (n=45)</td><td>+20.684 [+16.198, +25.412] (n=59)</td><td>+5.419 [+3.093, +8.150] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+10.088 [+6.404, +14.037] (n=60)</td><td>+7.863 [+5.385, +10.556] (n=60)</td><td>+1.756 [-0.129, +4.752] (n=60)</td><td>+3.726 [+1.475, +6.105] (n=60)</td><td>+1.558 [+0.537, +2.737] (n=60)</td><td>+0.316 [-0.312, +1.109] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Input × Gradient ／ 評価器 Reazon</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+8.191 [+4.642, +11.884] (n=60)</td><td>+12.588 [+9.099, +15.989] (n=60)</td><td>+25.699 [+21.860, +29.607] (n=60)</td><td>+24.443 [+19.939, +28.965] (n=60)</td><td>+27.534 [+22.466, +32.001] (n=60)</td><td>+21.855 [+18.498, +25.051] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+7.975 [+4.509, +11.530] (n=47)</td><td>+8.593 [+5.048, +12.371] (n=53)</td><td>+20.143 [+15.940, +24.293] (n=59)</td><td>+22.087 [+16.514, +28.024] (n=42)</td><td>+26.742 [+21.725, +31.457] (n=56)</td><td>+20.759 [+17.285, +24.261] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+13.912 [+10.069, +17.885] (n=51)</td><td>+22.458 [+16.781, +28.070] (n=29)</td><td>+20.945 [+17.355, +24.643] (n=60)</td><td>+27.767 [+22.298, +33.455] (n=46)</td><td>+28.582 [+24.412, +32.766] (n=60)</td><td>+20.216 [+17.058, +23.662] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+7.141 [+4.352, +9.986] (n=60)</td><td>+8.528 [+5.297, +11.851] (n=60)</td><td>+4.059 [+2.152, +6.128] (n=60)</td><td>+18.401 [+14.709, +22.065] (n=60)</td><td>+7.215 [+3.871, +10.566] (n=60)</td><td>+2.227 [+1.157, +3.394] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>SmoothGrad ／ 評価器 CSJ Transformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>-4.615 [-8.204, -0.999] (n=60)</td><td>+26.200 [+21.104, +31.182] (n=60)</td><td>+40.022 [+35.437, +44.661] (n=60)</td><td>+19.997 [+14.894, +24.902] (n=60)</td><td>+22.080 [+17.567, +26.613] (n=60)</td><td>+22.478 [+18.625, +26.366] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>-3.354 [-7.388, +0.683] (n=47)</td><td>+19.963 [+14.317, +25.816] (n=53)</td><td>+27.976 [+22.531, +33.231] (n=59)</td><td>+14.033 [+7.197, +21.256] (n=42)</td><td>+15.319 [+11.824, +18.613] (n=56)</td><td>+19.394 [+16.248, +22.440] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>-5.086 [-9.050, -1.288] (n=51)</td><td>+23.702 [+18.244, +29.467] (n=29)</td><td>+32.899 [+27.724, +38.022] (n=60)</td><td>+20.685 [+15.786, +25.879] (n=46)</td><td>+22.134 [+18.701, +25.577] (n=60)</td><td>+20.545 [+17.343, +23.820] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>-4.397 [-8.395, -0.646] (n=60)</td><td>+23.512 [+18.428, +28.927] (n=60)</td><td>+44.125 [+38.858, +49.342] (n=60)</td><td>+25.632 [+20.052, +31.492] (n=60)</td><td>+36.434 [+32.112, +40.821] (n=60)</td><td>+28.950 [+25.061, +32.680] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>SmoothGrad ／ 評価器 CSJ Conformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>-3.621 [-6.657, -0.954] (n=60)</td><td>-8.456 [-13.610, -3.681] (n=60)</td><td>+48.625 [+42.640, +54.014] (n=60)</td><td>-15.388 [-21.455, -9.565] (n=60)</td><td>+9.251 [+2.130, +16.374] (n=60)</td><td>+27.235 [+22.996, +31.636] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>-3.496 [-6.105, -1.128] (n=47)</td><td>-10.670 [-16.000, -5.796] (n=53)</td><td>+35.534 [+30.401, +40.310] (n=59)</td><td>-21.467 [-29.346, -13.635] (n=42)</td><td>+5.521 [-1.091, +11.748] (n=56)</td><td>+23.321 [+19.643, +27.201] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>-3.735 [-7.312, -0.702] (n=51)</td><td>-10.036 [-18.262, -2.818] (n=29)</td><td>+40.274 [+34.641, +45.647] (n=60)</td><td>-13.326 [-20.259, -6.627] (n=46)</td><td>+15.196 [+8.001, +22.041] (n=60)</td><td>+24.568 [+20.555, +28.651] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>-3.286 [-6.388, -0.537] (n=60)</td><td>-8.099 [-13.294, -3.317] (n=60)</td><td>+45.273 [+39.572, +50.699] (n=60)</td><td>-15.273 [-21.545, -9.150] (n=60)</td><td>+22.819 [+14.649, +30.762] (n=60)</td><td>+42.906 [+39.458, +46.283] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>SmoothGrad ／ 評価器 LaboroTV Conformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+0.125 [+0.000, +0.333] (n=60)</td><td>+6.665 [+3.471, +10.577] (n=60)</td><td>+37.748 [+31.420, +44.062] (n=60)</td><td>+41.005 [+31.604, +50.857] (n=60)</td><td>+40.600 [+33.728, +47.766] (n=60)</td><td>+22.337 [+19.060, +25.616] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+0.000 [+0.000, +0.000] (n=47)</td><td>+6.512 [+2.951, +10.915] (n=53)</td><td>+35.014 [+28.501, +42.165] (n=59)</td><td>+32.202 [+22.567, +42.395] (n=42)</td><td>+32.421 [+25.392, +39.432] (n=56)</td><td>+21.860 [+17.405, +26.923] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>-0.109 [-0.327, +0.000] (n=51)</td><td>+10.640 [+4.892, +17.849] (n=29)</td><td>+32.154 [+25.763, +38.910] (n=60)</td><td>+49.957 [+39.293, +60.111] (n=46)</td><td>+35.498 [+28.742, +42.704] (n=60)</td><td>+19.892 [+15.833, +24.361] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+0.163 [-0.033, +0.419] (n=60)</td><td>+6.898 [+3.589, +10.832] (n=60)</td><td>+51.607 [+44.664, +58.360] (n=60)</td><td>+40.263 [+30.875, +49.772] (n=60)</td><td>+54.778 [+46.978, +62.165] (n=60)</td><td>+24.393 [+18.586, +30.299] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>SmoothGrad ／ 評価器 Whisper large-v3</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+6.983 [+3.346, +10.869] (n=60)</td><td>+4.024 [+2.181, +5.905] (n=60)</td><td>+1.791 [+0.402, +3.374] (n=60)</td><td>+11.396 [+8.361, +14.670] (n=58)</td><td>+8.696 [+6.325, +11.107] (n=59)</td><td>+6.333 [+4.154, +8.715] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+5.499 [+0.920, +10.117] (n=47)</td><td>+7.054 [+4.662, +9.521] (n=53)</td><td>+5.156 [+3.419, +7.018] (n=59)</td><td>+12.673 [+9.146, +16.244] (n=42)</td><td>+9.049 [+6.647, +11.664] (n=55)</td><td>+5.865 [+3.847, +8.020] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+6.373 [+1.703, +11.137] (n=50)</td><td>+8.042 [+4.019, +12.437] (n=28)</td><td>+3.877 [+2.154, +5.772] (n=60)</td><td>+6.088 [+3.502, +8.742] (n=46)</td><td>+3.521 [+1.895, +5.188] (n=60)</td><td>+1.771 [+0.495, +3.182] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+9.840 [+5.875, +13.905] (n=59)</td><td>+7.925 [+5.379, +10.727] (n=60)</td><td>+3.293 [+1.006, +6.544] (n=60)</td><td>+3.858 [+1.644, +6.239] (n=59)</td><td>+1.783 [+0.250, +3.538] (n=60)</td><td>+0.544 [+0.008, +1.170] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>SmoothGrad ／ 評価器 Reazon</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+11.716 [+8.175, +15.446] (n=60)</td><td>+10.499 [+7.097, +13.904] (n=60)</td><td>+9.184 [+6.621, +11.878] (n=60)</td><td>+13.975 [+10.814, +17.286] (n=60)</td><td>+14.774 [+11.324, +18.093] (n=60)</td><td>+12.630 [+10.296, +14.977] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+9.235 [+5.565, +13.006] (n=47)</td><td>+7.019 [+3.673, +10.559] (n=53)</td><td>+11.359 [+8.706, +14.061] (n=59)</td><td>+12.684 [+8.220, +17.367] (n=42)</td><td>+13.365 [+9.634, +16.699] (n=56)</td><td>+12.583 [+10.138, +15.167] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+12.319 [+8.124, +16.765] (n=51)</td><td>+11.424 [+7.764, +15.300] (n=29)</td><td>+8.846 [+6.593, +11.111] (n=60)</td><td>+14.695 [+10.782, +18.683] (n=46)</td><td>+11.010 [+8.579, +13.503] (n=60)</td><td>+7.827 [+6.218, +9.449] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+5.316 [+2.602, +8.104] (n=60)</td><td>+8.881 [+5.320, +12.329] (n=60)</td><td>+7.048 [+4.883, +9.305] (n=60)</td><td>+9.984 [+6.972, +12.919] (n=60)</td><td>+5.986 [+3.366, +8.546] (n=60)</td><td>+2.576 [+1.431, +3.803] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Grad-CAM ／ 評価器 CSJ Transformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>-3.523 [-7.859, +0.545] (n=58)</td><td>+12.467 [+7.783, +17.168] (n=59)</td><td>+23.947 [+20.160, +27.796] (n=60)</td><td>+17.884 [+12.106, +23.732] (n=55)</td><td>+8.854 [+5.720, +12.080] (n=60)</td><td>+7.111 [+4.353, +9.855] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>-4.814 [-9.527, -0.238] (n=32)</td><td>+17.521 [+11.790, +23.393] (n=39)</td><td>+24.302 [+19.940, +28.767] (n=59)</td><td>+13.509 [+7.205, +20.008] (n=42)</td><td>+9.667 [+6.358, +13.025] (n=56)</td><td>+7.018 [+4.582, +9.406] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>-4.394 [-8.208, -0.559] (n=51)</td><td>+16.484 [+10.509, +22.805] (n=29)</td><td>+22.684 [+18.487, +27.173] (n=59)</td><td>+18.041 [+12.255, +23.961] (n=46)</td><td>+11.212 [+7.225, +15.256] (n=60)</td><td>+7.628 [+5.011, +10.141] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>-5.458 [-8.810, -2.138] (n=60)</td><td>+13.340 [+8.773, +18.136] (n=60)</td><td>+23.955 [+20.296, +27.667] (n=58)</td><td>+16.819 [+11.511, +22.044] (n=60)</td><td>+11.622 [+8.003, +15.231] (n=59)</td><td>+7.592 [+4.852, +10.463] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Grad-CAM ／ 評価器 CSJ Conformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>-3.923 [-6.956, -1.209] (n=58)</td><td>-8.990 [-14.173, -4.268] (n=59)</td><td>+29.046 [+24.765, +33.231] (n=60)</td><td>-18.573 [-24.894, -12.263] (n=55)</td><td>-2.903 [-8.489, +2.321] (n=60)</td><td>+8.878 [+6.126, +11.683] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>-3.468 [-6.862, -0.329] (n=32)</td><td>-11.904 [-18.235, -6.358] (n=39)</td><td>+29.462 [+24.768, +34.081] (n=59)</td><td>-17.498 [-24.784, -10.265] (n=42)</td><td>-2.748 [-8.339, +2.650] (n=56)</td><td>+8.228 [+5.866, +10.587] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>-4.600 [-8.192, -1.510] (n=51)</td><td>-10.826 [-18.970, -3.819] (n=29)</td><td>+28.091 [+23.360, +32.968] (n=59)</td><td>-15.805 [-22.531, -8.886] (n=46)</td><td>-1.824 [-7.564, +3.729] (n=60)</td><td>+8.843 [+6.475, +11.148] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>-3.774 [-6.723, -1.185] (n=60)</td><td>-9.127 [-14.150, -4.533] (n=60)</td><td>+29.996 [+25.433, +34.493] (n=58)</td><td>-18.053 [-24.249, -11.913] (n=60)</td><td>-2.161 [-7.675, +3.320] (n=59)</td><td>+8.760 [+6.295, +11.193] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Grad-CAM ／ 評価器 LaboroTV Conformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+0.000 [+0.000, +0.000] (n=58)</td><td>+6.853 [+3.512, +10.852] (n=59)</td><td>+39.509 [+33.122, +45.862] (n=60)</td><td>+35.932 [+26.632, +45.163] (n=55)</td><td>+28.066 [+21.317, +35.358] (n=60)</td><td>+10.626 [+7.873, +13.519] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+0.000 [+0.000, +0.000] (n=32)</td><td>+6.510 [+2.693, +11.395] (n=39)</td><td>+30.813 [+25.069, +36.871] (n=59)</td><td>+35.410 [+25.570, +45.577] (n=42)</td><td>+27.859 [+21.442, +34.453] (n=56)</td><td>+10.853 [+7.966, +13.885] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+0.000 [+0.000, +0.000] (n=51)</td><td>+11.450 [+5.481, +18.787] (n=29)</td><td>+39.326 [+32.274, +46.180] (n=59)</td><td>+46.221 [+36.392, +56.357] (n=46)</td><td>+31.748 [+24.745, +39.110] (n=60)</td><td>+12.445 [+9.492, +15.447] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+0.000 [+0.000, +0.000] (n=60)</td><td>+6.739 [+3.510, +10.670] (n=60)</td><td>+37.708 [+30.186, +45.432] (n=58)</td><td>+38.332 [+29.276, +48.003] (n=60)</td><td>+34.703 [+28.058, +41.738] (n=59)</td><td>+11.061 [+8.197, +13.858] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Grad-CAM ／ 評価器 Whisper large-v3</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+12.268 [+8.782, +15.847] (n=58)</td><td>+13.428 [+11.089, +15.860] (n=58)</td><td>+11.956 [+9.779, +14.273] (n=60)</td><td>+6.972 [+4.318, +9.523] (n=54)</td><td>+9.654 [+6.762, +12.833] (n=60)</td><td>+6.656 [+4.910, +8.483] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+15.464 [+9.822, +21.802] (n=32)</td><td>+12.636 [+9.755, +15.686] (n=39)</td><td>+8.847 [+6.597, +11.322] (n=59)</td><td>+9.403 [+5.476, +14.224] (n=41)</td><td>+9.366 [+7.135, +11.694] (n=56)</td><td>+7.734 [+5.475, +10.131] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+8.656 [+4.200, +13.383] (n=51)</td><td>+12.667 [+8.745, +17.251] (n=29)</td><td>+10.025 [+7.999, +12.105] (n=59)</td><td>+11.956 [+7.649, +16.607] (n=46)</td><td>+10.765 [+7.473, +15.501] (n=60)</td><td>+8.399 [+6.247, +10.776] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+13.088 [+9.188, +17.339] (n=59)</td><td>+13.048 [+9.946, +16.178] (n=60)</td><td>+7.919 [+5.595, +10.284] (n=58)</td><td>+8.437 [+5.884, +10.876] (n=60)</td><td>+9.353 [+6.900, +11.802] (n=59)</td><td>+7.402 [+5.379, +9.517] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Grad-CAM ／ 評価器 Reazon</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+6.621 [+3.217, +10.162] (n=58)</td><td>+10.022 [+6.900, +13.295] (n=59)</td><td>+12.599 [+10.418, +14.890] (n=60)</td><td>+13.016 [+9.416, +16.692] (n=55)</td><td>+9.571 [+6.429, +12.509] (n=60)</td><td>+8.768 [+6.744, +10.853] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+5.690 [+2.284, +9.395] (n=32)</td><td>+8.506 [+4.293, +12.740] (n=39)</td><td>+10.282 [+7.847, +12.796] (n=59)</td><td>+10.274 [+6.085, +14.388] (n=42)</td><td>+9.912 [+6.836, +12.846] (n=56)</td><td>+9.247 [+6.924, +11.750] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+5.170 [+1.973, +8.620] (n=51)</td><td>+10.239 [+7.197, +13.415] (n=29)</td><td>+12.716 [+10.165, +15.377] (n=59)</td><td>+13.908 [+10.259, +17.748] (n=46)</td><td>+13.308 [+9.704, +16.544] (n=60)</td><td>+9.600 [+7.618, +11.504] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+7.176 [+3.571, +11.046] (n=60)</td><td>+7.849 [+4.852, +10.796] (n=60)</td><td>+12.188 [+10.012, +14.361] (n=58)</td><td>+11.920 [+8.670, +15.188] (n=60)</td><td>+11.183 [+8.665, +13.628] (n=59)</td><td>+8.902 [+7.254, +10.607] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Attention Rollout ／ 評価器 CSJ Transformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>-5.054 [-8.440, -1.676] (n=60)</td><td>+11.232 [+6.527, +16.115] (n=60)</td><td>+18.888 [+14.808, +22.731] (n=60)</td><td>+18.024 [+12.440, +23.539] (n=60)</td><td>+9.403 [+6.263, +12.599] (n=60)</td><td>+6.597 [+4.276, +8.971] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>-3.299 [-6.875, +0.287] (n=47)</td><td>+12.487 [+7.760, +17.392] (n=53)</td><td>+16.214 [+11.476, +20.901] (n=59)</td><td>+13.702 [+7.579, +19.977] (n=42)</td><td>+6.092 [+2.811, +9.236] (n=56)</td><td>+4.197 [+1.745, +6.647] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>-6.116 [-10.005, -2.568] (n=51)</td><td>+14.105 [+8.892, +19.360] (n=29)</td><td>+16.551 [+12.324, +20.657] (n=60)</td><td>+14.832 [+9.491, +20.617] (n=46)</td><td>+4.349 [+1.488, +7.117] (n=60)</td><td>+4.221 [+1.931, +6.445] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>-6.544 [-10.245, -2.767] (n=60)</td><td>+12.621 [+8.158, +17.233] (n=60)</td><td>+18.336 [+14.939, +21.754] (n=60)</td><td>+15.512 [+10.228, +20.767] (n=60)</td><td>+8.103 [+5.283, +11.013] (n=60)</td><td>+5.747 [+3.870, +7.605] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Attention Rollout ／ 評価器 CSJ Conformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>-4.042 [-7.153, -1.279] (n=60)</td><td>-9.354 [-14.339, -4.828] (n=60)</td><td>+28.228 [+23.929, +32.631] (n=60)</td><td>-15.831 [-21.522, -10.344] (n=60)</td><td>-2.249 [-7.821, +3.025] (n=60)</td><td>+8.059 [+5.725, +10.576] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>-3.516 [-6.039, -1.203] (n=47)</td><td>-10.521 [-15.918, -5.542] (n=53)</td><td>+24.184 [+19.418, +28.949] (n=59)</td><td>-19.317 [-27.132, -11.620] (n=42)</td><td>-5.249 [-10.590, -0.250] (n=56)</td><td>+5.182 [+3.059, +7.255] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>-4.549 [-8.125, -1.444] (n=51)</td><td>-11.092 [-19.197, -4.040] (n=29)</td><td>+23.549 [+18.614, +28.331] (n=60)</td><td>-17.746 [-24.433, -10.992] (n=46)</td><td>-6.929 [-12.284, -1.705] (n=60)</td><td>+5.175 [+3.101, +7.118] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>-4.022 [-7.077, -1.296] (n=60)</td><td>-9.471 [-14.499, -4.893] (n=60)</td><td>+25.823 [+20.939, +30.656] (n=60)</td><td>-17.515 [-23.196, -11.867] (n=60)</td><td>-4.329 [-9.497, +0.620] (n=60)</td><td>+7.168 [+5.028, +9.284] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Attention Rollout ／ 評価器 LaboroTV Conformer</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+0.000 [+0.000, +0.000] (n=60)</td><td>+6.754 [+3.464, +10.703] (n=60)</td><td>+25.576 [+19.260, +32.587] (n=60)</td><td>+36.270 [+27.260, +45.758] (n=60)</td><td>+28.761 [+21.465, +36.500] (n=60)</td><td>+9.905 [+7.308, +12.669] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+0.000 [+0.000, +0.000] (n=47)</td><td>+6.978 [+3.390, +11.418] (n=53)</td><td>+30.728 [+23.639, +38.038] (n=59)</td><td>+32.797 [+23.122, +42.796] (n=42)</td><td>+24.574 [+17.903, +31.459] (n=56)</td><td>+10.395 [+7.968, +12.972] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+0.000 [+0.000, +0.000] (n=51)</td><td>+11.420 [+5.558, +18.701] (n=29)</td><td>+30.316 [+22.908, +37.789] (n=60)</td><td>+41.493 [+32.259, +51.159] (n=46)</td><td>+27.532 [+20.301, +35.192] (n=60)</td><td>+9.433 [+6.683, +12.339] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+0.000 [+0.000, +0.000] (n=60)</td><td>+6.739 [+3.510, +10.670] (n=60)</td><td>+20.635 [+15.070, +26.301] (n=60)</td><td>+32.134 [+24.097, +40.549] (n=60)</td><td>+16.662 [+11.432, +22.520] (n=60)</td><td>+5.698 [+3.848, +7.605] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Attention Rollout ／ 評価器 Whisper large-v3</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+7.798 [+4.525, +11.233] (n=60)</td><td>+9.747 [+7.275, +12.452] (n=60)</td><td>+5.981 [+4.008, +8.175] (n=60)</td><td>+8.380 [+5.424, +11.536] (n=60)</td><td>+7.467 [+5.400, +9.632] (n=60)</td><td>+5.646 [+4.131, +7.204] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+11.450 [+7.850, +15.210] (n=47)</td><td>+12.083 [+9.094, +15.147] (n=52)</td><td>+6.009 [+4.258, +7.818] (n=59)</td><td>+9.389 [+6.107, +13.210] (n=42)</td><td>+7.945 [+5.103, +11.164] (n=56)</td><td>+6.683 [+4.867, +8.563] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+4.945 [+2.218, +7.537] (n=51)</td><td>+9.646 [+6.162, +13.769] (n=29)</td><td>+5.953 [+4.143, +7.970] (n=60)</td><td>+5.419 [+2.808, +8.181] (n=46)</td><td>+6.499 [+4.429, +8.778] (n=60)</td><td>+6.008 [+3.617, +8.982] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+4.749 [+2.674, +6.798] (n=60)</td><td>+7.826 [+5.713, +10.007] (n=60)</td><td>+5.425 [+3.362, +7.819] (n=60)</td><td>+6.070 [+4.009, +8.214] (n=60)</td><td>+6.089 [+4.502, +7.749] (n=60)</td><td>+5.444 [+3.723, +7.144] (n=60)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>Attention Rollout ／ 評価器 Reazon</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>white_-5</th><th>white_+0</th><th>white_+10</th><th>traffic_-5</th><th>traffic_+0</th><th>traffic_+10</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>+3.852 [+1.412, +6.359] (n=60)</td><td>+5.850 [+2.647, +8.752] (n=60)</td><td>+6.091 [+4.254, +7.937] (n=60)</td><td>+10.013 [+6.883, +13.059] (n=60)</td><td>+7.148 [+4.531, +9.549] (n=60)</td><td>+6.776 [+5.108, +8.504] (n=60)</td></tr>
<tr><td>CSJ Conformer</td><td>+5.729 [+1.982, +9.689] (n=47)</td><td>+8.706 [+5.468, +11.980] (n=53)</td><td>+7.847 [+5.529, +10.016] (n=59)</td><td>+11.569 [+7.546, +15.705] (n=42)</td><td>+8.819 [+5.219, +12.114] (n=56)</td><td>+7.179 [+5.476, +8.947] (n=60)</td></tr>
<tr><td>LaboroTV Conformer</td><td>+3.161 [+0.435, +6.006] (n=51)</td><td>+7.576 [+4.662, +10.257] (n=29)</td><td>+6.296 [+4.336, +8.281] (n=60)</td><td>+8.573 [+6.129, +11.051] (n=46)</td><td>+7.542 [+4.358, +10.573] (n=60)</td><td>+6.893 [+5.055, +8.764] (n=60)</td></tr>
<tr><td>Whisper large-v3</td><td>+2.034 [-0.640, +4.834] (n=60)</td><td>+5.482 [+2.173, +8.588] (n=60)</td><td>+7.202 [+5.415, +9.024] (n=60)</td><td>+5.142 [+2.655, +7.635] (n=60)</td><td>+5.917 [+3.172, +8.476] (n=60)</td><td>+5.097 [+3.685, +6.508] (n=60)</td></tr>
</tbody></table></div>

</details>

### 追加③ 声の優勢度との関係（−15〜+30 dB・5 dB刻み10段階）

旧5組（50混合）および新30組（300混合）は、組内で声の音量を固定したまま雑音との比を **−15, −10, −5, 0, +5, +10, +15, +20, +25, +30 dB の10段階** に操作して声優勢度との順位相関および同一区画の追従相関を評価しています。

<details>
<summary>既存1000混合</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>手法</th><th>q–重要度 ρ</th><th>q–利得 ρ</th><th>J</th><th>ΔSI-SDR (dB)</th><th>ΔCER (pp)</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>絶対IG</td><td>0.430 (1000)</td><td>0.629 (1000)</td><td>0.067 (1000)</td><td>-0.030 (1000)</td><td>1.408 (1000)</td></tr>
<tr><td>CSJ Transformer</td><td>正IG</td><td>0.454 (1000)</td><td>0.686 (1000)</td><td>0.146 (1000)</td><td>-3.511 (1000)</td><td>9.150 (1000)</td></tr>
<tr><td>CSJ Transformer</td><td>Occlusion</td><td>0.350 (1000)</td><td>0.494 (1000)</td><td>0.023 (1000)</td><td>0.760 (1000)</td><td>9.030 (1000)</td></tr>
<tr><td>CSJ Transformer</td><td>Permutation SHAP</td><td>0.671 (1000)</td><td>0.618 (1000)</td><td>0.032 (1000)</td><td>1.400 (1000)</td><td>5.186 (1000)</td></tr>
<tr><td>CSJ Transformer</td><td>LIME</td><td>0.542 (1000)</td><td>0.570 (1000)</td><td>0.034 (1000)</td><td>1.221 (1000)</td><td>5.909 (1000)</td></tr>
<tr><td>CSJ Transformer</td><td>Saliency</td><td>0.135 (1000)</td><td>0.394 (1000)</td><td>0.010 (1000)</td><td>-0.749 (1000)</td><td>14.731 (1000)</td></tr>
<tr><td>CSJ Transformer</td><td>Input × Gradient</td><td>-0.063 (1000)</td><td>0.267 (1000)</td><td>-0.075 (1000)</td><td>-4.372 (1000)</td><td>29.039 (1000)</td></tr>
<tr><td>CSJ Transformer</td><td>SmoothGrad</td><td>0.192 (1000)</td><td>0.451 (1000)</td><td>0.023 (1000)</td><td>-0.012 (1000)</td><td>12.094 (1000)</td></tr>
<tr><td>CSJ Transformer</td><td>Grad-CAM</td><td>0.189 (990)</td><td>0.657 (990)</td><td>0.029 (990)</td><td>-0.850 (990)</td><td>11.244 (990)</td></tr>
<tr><td>CSJ Transformer</td><td>Attention Rollout</td><td>0.195 (1000)</td><td>0.682 (1000)</td><td>0.038 (1000)</td><td>-0.399 (1000)</td><td>7.886 (1000)</td></tr>
<tr><td>CSJ Conformer</td><td>絶対IG</td><td>0.401 (950)</td><td>0.711 (950)</td><td>0.078 (950)</td><td>0.430 (950)</td><td>1.094 (950)</td></tr>
<tr><td>CSJ Conformer</td><td>正IG</td><td>0.446 (950)</td><td>0.761 (950)</td><td>0.262 (950)</td><td>-2.216 (950)</td><td>7.973 (950)</td></tr>
<tr><td>CSJ Conformer</td><td>Occlusion</td><td>0.324 (950)</td><td>0.481 (950)</td><td>0.023 (950)</td><td>0.726 (950)</td><td>8.970 (950)</td></tr>
<tr><td>CSJ Conformer</td><td>Permutation SHAP</td><td>0.652 (950)</td><td>0.614 (950)</td><td>0.030 (950)</td><td>1.481 (950)</td><td>5.003 (950)</td></tr>
<tr><td>CSJ Conformer</td><td>LIME</td><td>0.524 (950)</td><td>0.560 (950)</td><td>0.032 (950)</td><td>1.334 (950)</td><td>6.530 (950)</td></tr>
<tr><td>CSJ Conformer</td><td>Saliency</td><td>0.144 (950)</td><td>0.412 (950)</td><td>0.016 (950)</td><td>-0.705 (950)</td><td>12.441 (950)</td></tr>
<tr><td>CSJ Conformer</td><td>Input × Gradient</td><td>-0.071 (950)</td><td>0.297 (950)</td><td>-0.047 (950)</td><td>-3.695 (950)</td><td>24.281 (950)</td></tr>
<tr><td>CSJ Conformer</td><td>SmoothGrad</td><td>0.238 (950)</td><td>0.440 (950)</td><td>0.029 (950)</td><td>-0.319 (950)</td><td>10.300 (950)</td></tr>
<tr><td>CSJ Conformer</td><td>Grad-CAM</td><td>0.286 (944)</td><td>0.672 (944)</td><td>0.032 (944)</td><td>-0.656 (944)</td><td>10.823 (944)</td></tr>
<tr><td>CSJ Conformer</td><td>Attention Rollout</td><td>0.255 (950)</td><td>0.701 (950)</td><td>0.051 (950)</td><td>-0.285 (950)</td><td>7.550 (950)</td></tr>
<tr><td>LaboroTV Conformer</td><td>絶対IG</td><td>0.626 (997)</td><td>0.812 (997)</td><td>0.245 (997)</td><td>1.820 (997)</td><td>0.359 (997)</td></tr>
<tr><td>LaboroTV Conformer</td><td>正IG</td><td>0.649 (997)</td><td>0.815 (997)</td><td>0.366 (997)</td><td>-0.325 (997)</td><td>1.906 (997)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Occlusion</td><td>0.442 (997)</td><td>0.520 (997)</td><td>0.024 (997)</td><td>0.888 (997)</td><td>8.060 (997)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Permutation SHAP</td><td>0.712 (997)</td><td>0.633 (997)</td><td>0.037 (997)</td><td>1.415 (997)</td><td>4.370 (997)</td></tr>
<tr><td>LaboroTV Conformer</td><td>LIME</td><td>0.591 (997)</td><td>0.573 (997)</td><td>0.038 (997)</td><td>1.081 (997)</td><td>6.034 (997)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Saliency</td><td>0.205 (997)</td><td>0.424 (997)</td><td>0.026 (997)</td><td>0.218 (997)</td><td>9.851 (997)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Input × Gradient</td><td>-0.041 (997)</td><td>0.288 (997)</td><td>-0.049 (997)</td><td>-3.707 (997)</td><td>22.931 (997)</td></tr>
<tr><td>LaboroTV Conformer</td><td>SmoothGrad</td><td>0.267 (997)</td><td>0.466 (997)</td><td>0.030 (997)</td><td>0.503 (997)</td><td>8.823 (997)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Grad-CAM</td><td>0.253 (995)</td><td>0.668 (995)</td><td>0.031 (995)</td><td>-0.754 (995)</td><td>10.548 (995)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Attention Rollout</td><td>0.377 (997)</td><td>0.747 (997)</td><td>0.069 (997)</td><td>0.069 (997)</td><td>6.945 (997)</td></tr>
<tr><td>Whisper large-v3</td><td>絶対IG</td><td>0.520 (1000)</td><td>0.807 (1000)</td><td>0.112 (1000)</td><td>1.701 (1000)</td><td>0.871 (1000)</td></tr>
<tr><td>Whisper large-v3</td><td>正IG</td><td>0.542 (1000)</td><td>0.785 (1000)</td><td>0.340 (1000)</td><td>-0.674 (1000)</td><td>11.607 (1000)</td></tr>
<tr><td>Whisper large-v3</td><td>Occlusion</td><td>0.334 (1000)</td><td>0.398 (1000)</td><td>0.025 (1000)</td><td>0.863 (1000)</td><td>9.439 (1000)</td></tr>
<tr><td>Whisper large-v3</td><td>Permutation SHAP</td><td>0.687 (999)</td><td>0.557 (999)</td><td>0.046 (999)</td><td>1.608 (999)</td><td>4.211 (999)</td></tr>
<tr><td>Whisper large-v3</td><td>LIME</td><td>0.517 (999)</td><td>0.455 (999)</td><td>0.034 (999)</td><td>0.914 (999)</td><td>7.371 (999)</td></tr>
<tr><td>Whisper large-v3</td><td>Saliency</td><td>-0.041 (999)</td><td>0.293 (999)</td><td>0.020 (999)</td><td>0.706 (999)</td><td>5.700 (999)</td></tr>
<tr><td>Whisper large-v3</td><td>Input × Gradient</td><td>0.325 (999)</td><td>0.440 (999)</td><td>0.025 (999)</td><td>1.432 (999)</td><td>5.083 (999)</td></tr>
<tr><td>Whisper large-v3</td><td>SmoothGrad</td><td>-0.022 (999)</td><td>0.305 (999)</td><td>0.023 (999)</td><td>0.762 (999)</td><td>5.424 (999)</td></tr>
<tr><td>Whisper large-v3</td><td>Grad-CAM</td><td>0.226 (972)</td><td>0.652 (972)</td><td>0.035 (972)</td><td>-0.634 (972)</td><td>10.051 (972)</td></tr>
<tr><td>Whisper large-v3</td><td>Attention Rollout</td><td>0.553 (999)</td><td>0.797 (999)</td><td>0.083 (999)</td><td>0.905 (999)</td><td>5.791 (999)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>旧5組の混ぜ直し（−15〜+30 dB・10段階）</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>手法</th><th>q–重要度 ρ</th><th>q–利得 ρ</th><th>J</th><th>ΔSI-SDR (dB)</th><th>ΔCER (pp)</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>絶対IG</td><td>0.503 (50)</td><td>0.583 (50)</td><td>0.058 (50)</td><td>-3.695 (50)</td><td>0.286 (50)</td></tr>
<tr><td>CSJ Transformer</td><td>正IG</td><td>0.521 (50)</td><td>0.609 (50)</td><td>0.133 (50)</td><td>-7.328 (50)</td><td>2.799 (50)</td></tr>
<tr><td>CSJ Transformer</td><td>Occlusion</td><td>0.227 (50)</td><td>0.533 (50)</td><td>0.014 (50)</td><td>-3.355 (50)</td><td>7.468 (50)</td></tr>
<tr><td>CSJ Transformer</td><td>Permutation SHAP</td><td>0.531 (50)</td><td>0.604 (50)</td><td>0.016 (50)</td><td>-1.546 (50)</td><td>4.533 (50)</td></tr>
<tr><td>CSJ Transformer</td><td>LIME</td><td>0.380 (50)</td><td>0.560 (50)</td><td>0.011 (50)</td><td>-1.957 (50)</td><td>5.430 (50)</td></tr>
<tr><td>CSJ Transformer</td><td>Saliency</td><td>0.339 (50)</td><td>0.532 (50)</td><td>0.040 (50)</td><td>-3.840 (50)</td><td>10.276 (50)</td></tr>
<tr><td>CSJ Transformer</td><td>Input × Gradient</td><td>0.065 (50)</td><td>0.415 (50)</td><td>-0.034 (50)</td><td>-7.951 (50)</td><td>16.633 (50)</td></tr>
<tr><td>CSJ Transformer</td><td>SmoothGrad</td><td>0.423 (50)</td><td>0.580 (50)</td><td>0.048 (50)</td><td>-2.780 (50)</td><td>9.780 (50)</td></tr>
<tr><td>CSJ Transformer</td><td>Grad-CAM</td><td>0.404 (46)</td><td>0.664 (46)</td><td>0.040 (46)</td><td>-3.976 (46)</td><td>8.502 (46)</td></tr>
<tr><td>CSJ Transformer</td><td>Attention Rollout</td><td>0.247 (50)</td><td>0.617 (50)</td><td>0.045 (50)</td><td>-3.795 (50)</td><td>5.417 (50)</td></tr>
<tr><td>CSJ Conformer</td><td>絶対IG</td><td>0.435 (41)</td><td>0.593 (41)</td><td>0.093 (41)</td><td>-3.912 (41)</td><td>0.231 (41)</td></tr>
<tr><td>CSJ Conformer</td><td>正IG</td><td>0.459 (41)</td><td>0.599 (41)</td><td>0.230 (41)</td><td>-7.751 (41)</td><td>3.144 (41)</td></tr>
<tr><td>CSJ Conformer</td><td>Occlusion</td><td>0.160 (41)</td><td>0.467 (41)</td><td>-0.005 (41)</td><td>-3.832 (41)</td><td>6.930 (41)</td></tr>
<tr><td>CSJ Conformer</td><td>Permutation SHAP</td><td>0.585 (41)</td><td>0.656 (41)</td><td>0.027 (41)</td><td>-1.572 (41)</td><td>2.215 (41)</td></tr>
<tr><td>CSJ Conformer</td><td>LIME</td><td>0.443 (41)</td><td>0.601 (41)</td><td>0.039 (41)</td><td>-1.869 (41)</td><td>2.824 (41)</td></tr>
<tr><td>CSJ Conformer</td><td>Saliency</td><td>0.323 (41)</td><td>0.513 (41)</td><td>0.036 (41)</td><td>-3.855 (41)</td><td>5.993 (41)</td></tr>
<tr><td>CSJ Conformer</td><td>Input × Gradient</td><td>0.004 (41)</td><td>0.411 (41)</td><td>-0.020 (41)</td><td>-9.355 (41)</td><td>16.285 (41)</td></tr>
<tr><td>CSJ Conformer</td><td>SmoothGrad</td><td>0.374 (41)</td><td>0.521 (41)</td><td>0.037 (41)</td><td>-3.650 (41)</td><td>5.998 (41)</td></tr>
<tr><td>CSJ Conformer</td><td>Grad-CAM</td><td>0.351 (37)</td><td>0.622 (37)</td><td>0.042 (37)</td><td>-6.243 (37)</td><td>8.050 (37)</td></tr>
<tr><td>CSJ Conformer</td><td>Attention Rollout</td><td>0.239 (41)</td><td>0.476 (41)</td><td>0.018 (41)</td><td>-5.502 (41)</td><td>4.198 (41)</td></tr>
<tr><td>LaboroTV Conformer</td><td>絶対IG</td><td>0.636 (50)</td><td>0.703 (50)</td><td>0.228 (50)</td><td>-1.921 (50)</td><td>-2.281 (50)</td></tr>
<tr><td>LaboroTV Conformer</td><td>正IG</td><td>0.653 (50)</td><td>0.690 (50)</td><td>0.329 (50)</td><td>-4.853 (50)</td><td>-3.804 (50)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Occlusion</td><td>0.320 (50)</td><td>0.543 (50)</td><td>0.014 (50)</td><td>-2.732 (50)</td><td>8.337 (50)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Permutation SHAP</td><td>0.599 (50)</td><td>0.642 (50)</td><td>0.022 (50)</td><td>-0.843 (50)</td><td>2.719 (50)</td></tr>
<tr><td>LaboroTV Conformer</td><td>LIME</td><td>0.452 (50)</td><td>0.557 (50)</td><td>0.015 (50)</td><td>-2.577 (50)</td><td>5.999 (50)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Saliency</td><td>0.275 (50)</td><td>0.506 (50)</td><td>0.016 (50)</td><td>-3.205 (50)</td><td>6.862 (50)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Input × Gradient</td><td>-0.029 (50)</td><td>0.373 (50)</td><td>-0.069 (50)</td><td>-8.357 (50)</td><td>15.409 (50)</td></tr>
<tr><td>LaboroTV Conformer</td><td>SmoothGrad</td><td>0.374 (50)</td><td>0.549 (50)</td><td>0.024 (50)</td><td>-2.723 (50)</td><td>6.684 (50)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Grad-CAM</td><td>0.344 (49)</td><td>0.582 (49)</td><td>0.032 (49)</td><td>-4.069 (49)</td><td>8.227 (49)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Attention Rollout</td><td>0.324 (50)</td><td>0.620 (50)</td><td>0.049 (50)</td><td>-3.655 (50)</td><td>5.305 (50)</td></tr>
<tr><td>Whisper large-v3</td><td>絶対IG</td><td>0.477 (50)</td><td>0.691 (50)</td><td>0.121 (50)</td><td>-1.178 (50)</td><td>0.807 (50)</td></tr>
<tr><td>Whisper large-v3</td><td>正IG</td><td>0.514 (50)</td><td>0.622 (50)</td><td>0.323 (50)</td><td>-4.524 (50)</td><td>5.299 (50)</td></tr>
<tr><td>Whisper large-v3</td><td>Occlusion</td><td>0.225 (50)</td><td>0.390 (50)</td><td>0.007 (50)</td><td>-4.019 (50)</td><td>9.799 (50)</td></tr>
<tr><td>Whisper large-v3</td><td>Permutation SHAP</td><td>0.592 (50)</td><td>0.516 (50)</td><td>0.036 (50)</td><td>-1.322 (50)</td><td>2.990 (50)</td></tr>
<tr><td>Whisper large-v3</td><td>LIME</td><td>0.426 (50)</td><td>0.434 (50)</td><td>0.039 (50)</td><td>-4.000 (50)</td><td>6.727 (50)</td></tr>
<tr><td>Whisper large-v3</td><td>Saliency</td><td>-0.085 (50)</td><td>0.301 (50)</td><td>0.017 (50)</td><td>-2.849 (50)</td><td>3.410 (50)</td></tr>
<tr><td>Whisper large-v3</td><td>Input × Gradient</td><td>0.181 (50)</td><td>0.404 (50)</td><td>0.027 (50)</td><td>-1.966 (50)</td><td>2.650 (50)</td></tr>
<tr><td>Whisper large-v3</td><td>SmoothGrad</td><td>-0.063 (50)</td><td>0.312 (50)</td><td>0.017 (50)</td><td>-2.559 (50)</td><td>3.207 (50)</td></tr>
<tr><td>Whisper large-v3</td><td>Grad-CAM</td><td>0.138 (50)</td><td>0.466 (50)</td><td>-0.008 (50)</td><td>-4.919 (50)</td><td>9.916 (50)</td></tr>
<tr><td>Whisper large-v3</td><td>Attention Rollout</td><td>0.556 (50)</td><td>0.773 (50)</td><td>0.073 (50)</td><td>-2.562 (50)</td><td>5.034 (50)</td></tr>
</tbody></table></div>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>手法</th><th>寄与シェア追従 ρ</th><th>実出力利得追従 ρ</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>絶対IG</td><td>+0.107 [-0.114, +0.282] (n=5)</td><td>+0.453 [+0.367, +0.556] (n=5)</td></tr>
<tr><td>CSJ Transformer</td><td>正IG</td><td>+0.093 [-0.122, +0.254] (n=5)</td><td>+0.583 [+0.506, +0.657] (n=5)</td></tr>
<tr><td>CSJ Transformer</td><td>Occlusion</td><td>-0.179 [-0.283, -0.077] (n=5)</td><td>+0.311 [+0.266, +0.384] (n=5)</td></tr>
<tr><td>CSJ Transformer</td><td>Permutation SHAP</td><td>+0.092 [+0.009, +0.165] (n=5)</td><td>+0.398 [+0.298, +0.447] (n=5)</td></tr>
<tr><td>CSJ Transformer</td><td>LIME</td><td>+0.003 [-0.105, +0.093] (n=5)</td><td>+0.359 [+0.263, +0.462] (n=5)</td></tr>
<tr><td>CSJ Transformer</td><td>Saliency</td><td>-0.188 [-0.388, -0.032] (n=5)</td><td>+0.334 [+0.269, +0.373] (n=5)</td></tr>
<tr><td>CSJ Transformer</td><td>Input × Gradient</td><td>-0.221 [-0.417, -0.043] (n=5)</td><td>+0.224 [+0.159, +0.316] (n=5)</td></tr>
<tr><td>CSJ Transformer</td><td>SmoothGrad</td><td>-0.187 [-0.396, -0.056] (n=5)</td><td>+0.375 [+0.305, +0.437] (n=5)</td></tr>
<tr><td>CSJ Transformer</td><td>Grad-CAM</td><td>-0.028 [-0.122, +0.067] (n=2)</td><td>+0.781 [+0.752, +0.811] (n=2)</td></tr>
<tr><td>CSJ Transformer</td><td>Attention Rollout</td><td>+0.048 [-0.031, +0.170] (n=5)</td><td>+0.789 [+0.730, +0.863] (n=5)</td></tr>
<tr><td>CSJ Conformer</td><td>絶対IG</td><td>-0.009 [-0.009, -0.009] (n=1)</td><td>+0.427 [+0.427, +0.427] (n=1)</td></tr>
<tr><td>CSJ Conformer</td><td>正IG</td><td>-0.050 [-0.050, -0.050] (n=1)</td><td>+0.514 [+0.514, +0.514] (n=1)</td></tr>
<tr><td>CSJ Conformer</td><td>Occlusion</td><td>-0.509 [-0.509, -0.509] (n=1)</td><td>+0.214 [+0.214, +0.214] (n=1)</td></tr>
<tr><td>CSJ Conformer</td><td>Permutation SHAP</td><td>+0.049 [+0.049, +0.049] (n=1)</td><td>+0.347 [+0.347, +0.347] (n=1)</td></tr>
<tr><td>CSJ Conformer</td><td>LIME</td><td>-0.032 [-0.032, -0.032] (n=1)</td><td>+0.387 [+0.387, +0.387] (n=1)</td></tr>
<tr><td>CSJ Conformer</td><td>Saliency</td><td>-0.142 [-0.142, -0.142] (n=1)</td><td>+0.300 [+0.300, +0.300] (n=1)</td></tr>
<tr><td>CSJ Conformer</td><td>Input × Gradient</td><td>-0.195 [-0.195, -0.195] (n=1)</td><td>+0.210 [+0.210, +0.210] (n=1)</td></tr>
<tr><td>CSJ Conformer</td><td>SmoothGrad</td><td>-0.182 [-0.182, -0.182] (n=1)</td><td>+0.312 [+0.312, +0.312] (n=1)</td></tr>
<tr><td>CSJ Conformer</td><td>Grad-CAM</td><td>+0.363 [+0.363, +0.363] (n=1)</td><td>+0.742 [+0.742, +0.742] (n=1)</td></tr>
<tr><td>CSJ Conformer</td><td>Attention Rollout</td><td>+0.102 [+0.102, +0.102] (n=1)</td><td>+0.755 [+0.755, +0.755] (n=1)</td></tr>
<tr><td>LaboroTV Conformer</td><td>絶対IG</td><td>+0.070 [-0.045, +0.199] (n=5)</td><td>+0.630 [+0.534, +0.699] (n=5)</td></tr>
<tr><td>LaboroTV Conformer</td><td>正IG</td><td>+0.060 [-0.043, +0.206] (n=5)</td><td>+0.717 [+0.629, +0.790] (n=5)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Occlusion</td><td>-0.047 [-0.319, +0.198] (n=5)</td><td>+0.319 [+0.266, +0.352] (n=5)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Permutation SHAP</td><td>+0.078 [-0.048, +0.171] (n=5)</td><td>+0.433 [+0.354, +0.506] (n=5)</td></tr>
<tr><td>LaboroTV Conformer</td><td>LIME</td><td>+0.094 [+0.028, +0.158] (n=5)</td><td>+0.380 [+0.350, +0.407] (n=5)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Saliency</td><td>-0.017 [-0.159, +0.107] (n=5)</td><td>+0.295 [+0.235, +0.329] (n=5)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Input × Gradient</td><td>-0.069 [-0.224, +0.041] (n=5)</td><td>+0.197 [+0.127, +0.282] (n=5)</td></tr>
<tr><td>LaboroTV Conformer</td><td>SmoothGrad</td><td>-0.005 [-0.118, +0.109] (n=5)</td><td>+0.336 [+0.313, +0.363] (n=5)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Grad-CAM</td><td>+0.046 [-0.082, +0.156] (n=4)</td><td>+0.736 [+0.723, +0.748] (n=4)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Attention Rollout</td><td>+0.009 [-0.059, +0.088] (n=5)</td><td>+0.781 [+0.740, +0.831] (n=5)</td></tr>
<tr><td>Whisper large-v3</td><td>絶対IG</td><td>+0.025 [-0.055, +0.138] (n=5)</td><td>+0.694 [+0.613, +0.781] (n=5)</td></tr>
<tr><td>Whisper large-v3</td><td>正IG</td><td>+0.009 [-0.058, +0.098] (n=5)</td><td>+0.731 [+0.641, +0.816] (n=5)</td></tr>
<tr><td>Whisper large-v3</td><td>Occlusion</td><td>-0.050 [-0.498, +0.335] (n=5)</td><td>+0.334 [+0.270, +0.431] (n=5)</td></tr>
<tr><td>Whisper large-v3</td><td>Permutation SHAP</td><td>+0.132 [+0.047, +0.235] (n=5)</td><td>+0.409 [+0.329, +0.494] (n=5)</td></tr>
<tr><td>Whisper large-v3</td><td>LIME</td><td>+0.051 [-0.077, +0.195] (n=5)</td><td>+0.344 [+0.292, +0.380] (n=5)</td></tr>
<tr><td>Whisper large-v3</td><td>Saliency</td><td>-0.036 [-0.113, +0.050] (n=5)</td><td>+0.405 [+0.347, +0.492] (n=5)</td></tr>
<tr><td>Whisper large-v3</td><td>Input × Gradient</td><td>-0.047 [-0.130, +0.008] (n=5)</td><td>+0.348 [+0.255, +0.450] (n=5)</td></tr>
<tr><td>Whisper large-v3</td><td>SmoothGrad</td><td>-0.055 [-0.142, +0.047] (n=5)</td><td>+0.409 [+0.343, +0.472] (n=5)</td></tr>
<tr><td>Whisper large-v3</td><td>Grad-CAM</td><td>-0.038 [-0.214, +0.133] (n=5)</td><td>+0.748 [+0.715, +0.775] (n=5)</td></tr>
<tr><td>Whisper large-v3</td><td>Attention Rollout</td><td>+0.047 [-0.071, +0.175] (n=5)</td><td>+0.857 [+0.755, +0.986] (n=5)</td></tr>
</tbody></table></div>

</details>

<details>
<summary>新30組の混ぜ直し（−15〜+30 dB・10段階）</summary>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>手法</th><th>q–重要度 ρ</th><th>q–利得 ρ</th><th>J</th><th>ΔSI-SDR (dB)</th><th>ΔCER (pp)</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>絶対IG</td><td>0.411 (300)</td><td>0.530 (300)</td><td>0.054 (300)</td><td>-3.784 (300)</td><td>-0.777 (300)</td></tr>
<tr><td>CSJ Transformer</td><td>正IG</td><td>0.436 (300)</td><td>0.529 (300)</td><td>0.130 (300)</td><td>-7.452 (300)</td><td>3.366 (300)</td></tr>
<tr><td>CSJ Transformer</td><td>Occlusion</td><td>0.253 (300)</td><td>0.437 (300)</td><td>0.018 (300)</td><td>-2.491 (300)</td><td>7.181 (300)</td></tr>
<tr><td>CSJ Transformer</td><td>Permutation SHAP</td><td>0.565 (300)</td><td>0.546 (300)</td><td>0.037 (300)</td><td>-1.430 (300)</td><td>3.832 (300)</td></tr>
<tr><td>CSJ Transformer</td><td>LIME</td><td>0.408 (300)</td><td>0.473 (300)</td><td>0.023 (300)</td><td>-1.712 (300)</td><td>5.449 (300)</td></tr>
<tr><td>CSJ Transformer</td><td>Saliency</td><td>0.201 (300)</td><td>0.381 (300)</td><td>0.010 (300)</td><td>-3.351 (300)</td><td>9.883 (300)</td></tr>
<tr><td>CSJ Transformer</td><td>Input × Gradient</td><td>-0.031 (300)</td><td>0.258 (300)</td><td>-0.063 (300)</td><td>-8.262 (300)</td><td>16.886 (300)</td></tr>
<tr><td>CSJ Transformer</td><td>SmoothGrad</td><td>0.275 (300)</td><td>0.422 (300)</td><td>0.019 (300)</td><td>-2.411 (300)</td><td>8.916 (300)</td></tr>
<tr><td>CSJ Transformer</td><td>Grad-CAM</td><td>0.240 (279)</td><td>0.595 (279)</td><td>0.028 (279)</td><td>-4.720 (279)</td><td>7.818 (279)</td></tr>
<tr><td>CSJ Transformer</td><td>Attention Rollout</td><td>0.096 (300)</td><td>0.493 (300)</td><td>0.002 (300)</td><td>-5.157 (300)</td><td>7.467 (300)</td></tr>
<tr><td>CSJ Conformer</td><td>絶対IG</td><td>0.382 (262)</td><td>0.544 (262)</td><td>0.078 (262)</td><td>-3.715 (262)</td><td>-0.800 (262)</td></tr>
<tr><td>CSJ Conformer</td><td>正IG</td><td>0.419 (262)</td><td>0.571 (262)</td><td>0.201 (262)</td><td>-7.385 (262)</td><td>3.499 (262)</td></tr>
<tr><td>CSJ Conformer</td><td>Occlusion</td><td>0.162 (262)</td><td>0.399 (262)</td><td>0.005 (262)</td><td>-3.806 (262)</td><td>8.600 (262)</td></tr>
<tr><td>CSJ Conformer</td><td>Permutation SHAP</td><td>0.569 (262)</td><td>0.558 (262)</td><td>0.030 (262)</td><td>-1.359 (262)</td><td>3.589 (262)</td></tr>
<tr><td>CSJ Conformer</td><td>LIME</td><td>0.361 (262)</td><td>0.475 (262)</td><td>0.020 (262)</td><td>-2.465 (262)</td><td>6.003 (262)</td></tr>
<tr><td>CSJ Conformer</td><td>Saliency</td><td>0.174 (262)</td><td>0.379 (262)</td><td>0.011 (262)</td><td>-4.418 (262)</td><td>9.113 (262)</td></tr>
<tr><td>CSJ Conformer</td><td>Input × Gradient</td><td>-0.082 (262)</td><td>0.256 (262)</td><td>-0.067 (262)</td><td>-9.018 (262)</td><td>15.177 (262)</td></tr>
<tr><td>CSJ Conformer</td><td>SmoothGrad</td><td>0.253 (262)</td><td>0.407 (262)</td><td>0.023 (262)</td><td>-3.777 (262)</td><td>8.655 (262)</td></tr>
<tr><td>CSJ Conformer</td><td>Grad-CAM</td><td>0.315 (242)</td><td>0.596 (242)</td><td>0.044 (242)</td><td>-5.058 (242)</td><td>7.412 (242)</td></tr>
<tr><td>CSJ Conformer</td><td>Attention Rollout</td><td>0.076 (262)</td><td>0.546 (262)</td><td>0.032 (262)</td><td>-4.957 (262)</td><td>5.098 (262)</td></tr>
<tr><td>LaboroTV Conformer</td><td>絶対IG</td><td>0.565 (292)</td><td>0.644 (292)</td><td>0.218 (292)</td><td>-2.085 (292)</td><td>-2.414 (292)</td></tr>
<tr><td>LaboroTV Conformer</td><td>正IG</td><td>0.590 (292)</td><td>0.643 (292)</td><td>0.316 (292)</td><td>-5.106 (292)</td><td>-3.768 (292)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Occlusion</td><td>0.326 (292)</td><td>0.438 (292)</td><td>0.012 (292)</td><td>-2.894 (292)</td><td>7.531 (292)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Permutation SHAP</td><td>0.593 (292)</td><td>0.549 (292)</td><td>0.037 (292)</td><td>-1.502 (292)</td><td>3.873 (292)</td></tr>
<tr><td>LaboroTV Conformer</td><td>LIME</td><td>0.471 (292)</td><td>0.499 (292)</td><td>0.028 (292)</td><td>-2.279 (292)</td><td>4.513 (292)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Saliency</td><td>0.326 (292)</td><td>0.439 (292)</td><td>0.035 (292)</td><td>-2.187 (292)</td><td>5.151 (292)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Input × Gradient</td><td>0.036 (292)</td><td>0.287 (292)</td><td>-0.050 (292)</td><td>-8.074 (292)</td><td>13.604 (292)</td></tr>
<tr><td>LaboroTV Conformer</td><td>SmoothGrad</td><td>0.378 (292)</td><td>0.473 (292)</td><td>0.036 (292)</td><td>-1.762 (292)</td><td>5.596 (292)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Grad-CAM</td><td>0.335 (280)</td><td>0.610 (280)</td><td>0.046 (280)</td><td>-4.282 (280)</td><td>6.832 (280)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Attention Rollout</td><td>0.341 (292)</td><td>0.630 (292)</td><td>0.050 (292)</td><td>-3.830 (292)</td><td>5.101 (292)</td></tr>
<tr><td>Whisper large-v3</td><td>絶対IG</td><td>0.483 (300)</td><td>0.659 (300)</td><td>0.115 (300)</td><td>-1.280 (300)</td><td>-0.572 (300)</td></tr>
<tr><td>Whisper large-v3</td><td>正IG</td><td>0.504 (300)</td><td>0.577 (300)</td><td>0.296 (300)</td><td>-5.115 (300)</td><td>5.209 (300)</td></tr>
<tr><td>Whisper large-v3</td><td>Occlusion</td><td>0.297 (300)</td><td>0.316 (300)</td><td>0.022 (300)</td><td>-3.001 (300)</td><td>7.038 (300)</td></tr>
<tr><td>Whisper large-v3</td><td>Permutation SHAP</td><td>0.594 (300)</td><td>0.456 (300)</td><td>0.045 (300)</td><td>-1.142 (300)</td><td>3.556 (300)</td></tr>
<tr><td>Whisper large-v3</td><td>LIME</td><td>0.452 (300)</td><td>0.367 (300)</td><td>0.026 (300)</td><td>-2.802 (300)</td><td>6.312 (300)</td></tr>
<tr><td>Whisper large-v3</td><td>Saliency</td><td>0.111 (300)</td><td>0.309 (300)</td><td>0.022 (300)</td><td>-2.121 (300)</td><td>3.015 (300)</td></tr>
<tr><td>Whisper large-v3</td><td>Input × Gradient</td><td>0.306 (300)</td><td>0.391 (300)</td><td>0.029 (300)</td><td>-1.384 (300)</td><td>3.422 (300)</td></tr>
<tr><td>Whisper large-v3</td><td>SmoothGrad</td><td>0.132 (300)</td><td>0.321 (300)</td><td>0.025 (300)</td><td>-2.096 (300)</td><td>2.620 (300)</td></tr>
<tr><td>Whisper large-v3</td><td>Grad-CAM</td><td>0.140 (296)</td><td>0.497 (296)</td><td>-0.001 (296)</td><td>-4.967 (296)</td><td>9.312 (296)</td></tr>
<tr><td>Whisper large-v3</td><td>Attention Rollout</td><td>0.477 (300)</td><td>0.712 (300)</td><td>0.087 (300)</td><td>-2.460 (300)</td><td>4.203 (300)</td></tr>
</tbody></table></div>

<div class='table-wrap'><table><thead><tr><th>生成ASR</th><th>手法</th><th>寄与シェア追従 ρ</th><th>実出力利得追従 ρ</th></tr></thead><tbody>
<tr><td>CSJ Transformer</td><td>絶対IG</td><td>+0.091 [+0.030, +0.144] (n=30)</td><td>+0.489 [+0.444, +0.534] (n=30)</td></tr>
<tr><td>CSJ Transformer</td><td>正IG</td><td>+0.090 [+0.032, +0.138] (n=30)</td><td>+0.607 [+0.549, +0.664] (n=30)</td></tr>
<tr><td>CSJ Transformer</td><td>Occlusion</td><td>-0.185 [-0.238, -0.129] (n=30)</td><td>+0.332 [+0.289, +0.371] (n=30)</td></tr>
<tr><td>CSJ Transformer</td><td>Permutation SHAP</td><td>+0.100 [+0.044, +0.153] (n=30)</td><td>+0.419 [+0.363, +0.469] (n=30)</td></tr>
<tr><td>CSJ Transformer</td><td>LIME</td><td>-0.017 [-0.071, +0.038] (n=30)</td><td>+0.359 [+0.311, +0.410] (n=30)</td></tr>
<tr><td>CSJ Transformer</td><td>Saliency</td><td>-0.180 [-0.241, -0.117] (n=30)</td><td>+0.337 [+0.273, +0.389] (n=30)</td></tr>
<tr><td>CSJ Transformer</td><td>Input × Gradient</td><td>-0.222 [-0.287, -0.153] (n=30)</td><td>+0.252 [+0.179, +0.322] (n=30)</td></tr>
<tr><td>CSJ Transformer</td><td>SmoothGrad</td><td>-0.180 [-0.239, -0.122] (n=30)</td><td>+0.360 [+0.298, +0.410] (n=30)</td></tr>
<tr><td>CSJ Transformer</td><td>Grad-CAM</td><td>+0.075 [+0.010, +0.146] (n=15)</td><td>+0.704 [+0.625, +0.763] (n=15)</td></tr>
<tr><td>CSJ Transformer</td><td>Attention Rollout</td><td>+0.045 [-0.004, +0.096] (n=30)</td><td>+0.735 [+0.667, +0.809] (n=30)</td></tr>
<tr><td>CSJ Conformer</td><td>絶対IG</td><td>+0.068 [+0.003, +0.143] (n=9)</td><td>+0.628 [+0.568, +0.706] (n=9)</td></tr>
<tr><td>CSJ Conformer</td><td>正IG</td><td>+0.087 [+0.014, +0.170] (n=9)</td><td>+0.700 [+0.623, +0.760] (n=9)</td></tr>
<tr><td>CSJ Conformer</td><td>Occlusion</td><td>-0.217 [-0.340, -0.117] (n=9)</td><td>+0.328 [+0.274, +0.384] (n=9)</td></tr>
<tr><td>CSJ Conformer</td><td>Permutation SHAP</td><td>+0.134 [+0.019, +0.261] (n=9)</td><td>+0.389 [+0.338, +0.442] (n=9)</td></tr>
<tr><td>CSJ Conformer</td><td>LIME</td><td>+0.027 [-0.018, +0.069] (n=9)</td><td>+0.375 [+0.330, +0.423] (n=9)</td></tr>
<tr><td>CSJ Conformer</td><td>Saliency</td><td>-0.246 [-0.333, -0.133] (n=9)</td><td>+0.336 [+0.273, +0.414] (n=9)</td></tr>
<tr><td>CSJ Conformer</td><td>Input × Gradient</td><td>-0.250 [-0.348, -0.106] (n=9)</td><td>+0.232 [+0.129, +0.343] (n=9)</td></tr>
<tr><td>CSJ Conformer</td><td>SmoothGrad</td><td>-0.260 [-0.368, -0.151] (n=9)</td><td>+0.341 [+0.275, +0.451] (n=9)</td></tr>
<tr><td>CSJ Conformer</td><td>Grad-CAM</td><td>+0.113 [-0.157, +0.426] (n=6)</td><td>+0.794 [+0.749, +0.856] (n=6)</td></tr>
<tr><td>CSJ Conformer</td><td>Attention Rollout</td><td>-0.039 [-0.075, +0.002] (n=9)</td><td>+0.801 [+0.759, +0.879] (n=9)</td></tr>
<tr><td>LaboroTV Conformer</td><td>絶対IG</td><td>+0.071 [+0.016, +0.125] (n=23)</td><td>+0.653 [+0.598, +0.708] (n=23)</td></tr>
<tr><td>LaboroTV Conformer</td><td>正IG</td><td>+0.064 [+0.006, +0.120] (n=23)</td><td>+0.750 [+0.698, +0.792] (n=23)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Occlusion</td><td>-0.039 [-0.157, +0.083] (n=23)</td><td>+0.338 [+0.291, +0.383] (n=23)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Permutation SHAP</td><td>+0.179 [+0.131, +0.231] (n=23)</td><td>+0.417 [+0.357, +0.473] (n=23)</td></tr>
<tr><td>LaboroTV Conformer</td><td>LIME</td><td>+0.091 [+0.048, +0.134] (n=23)</td><td>+0.392 [+0.351, +0.433] (n=23)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Saliency</td><td>+0.060 [-0.012, +0.143] (n=23)</td><td>+0.374 [+0.305, +0.450] (n=23)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Input × Gradient</td><td>+0.042 [-0.035, +0.124] (n=23)</td><td>+0.262 [+0.201, +0.326] (n=23)</td></tr>
<tr><td>LaboroTV Conformer</td><td>SmoothGrad</td><td>+0.069 [-0.009, +0.150] (n=23)</td><td>+0.385 [+0.329, +0.447] (n=23)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Grad-CAM</td><td>+0.154 [+0.050, +0.255] (n=16)</td><td>+0.752 [+0.684, +0.816] (n=16)</td></tr>
<tr><td>LaboroTV Conformer</td><td>Attention Rollout</td><td>+0.016 [-0.071, +0.114] (n=23)</td><td>+0.788 [+0.737, +0.845] (n=23)</td></tr>
<tr><td>Whisper large-v3</td><td>絶対IG</td><td>+0.008 [-0.039, +0.059] (n=30)</td><td>+0.685 [+0.630, +0.735] (n=30)</td></tr>
<tr><td>Whisper large-v3</td><td>正IG</td><td>-0.002 [-0.042, +0.041] (n=30)</td><td>+0.723 [+0.663, +0.778] (n=30)</td></tr>
<tr><td>Whisper large-v3</td><td>Occlusion</td><td>-0.004 [-0.100, +0.094] (n=30)</td><td>+0.333 [+0.288, +0.384] (n=30)</td></tr>
<tr><td>Whisper large-v3</td><td>Permutation SHAP</td><td>+0.188 [+0.149, +0.232] (n=30)</td><td>+0.433 [+0.378, +0.488] (n=30)</td></tr>
<tr><td>Whisper large-v3</td><td>LIME</td><td>+0.099 [+0.049, +0.153] (n=30)</td><td>+0.376 [+0.319, +0.440] (n=30)</td></tr>
<tr><td>Whisper large-v3</td><td>Saliency</td><td>-0.017 [-0.076, +0.036] (n=30)</td><td>+0.360 [+0.286, +0.440] (n=30)</td></tr>
<tr><td>Whisper large-v3</td><td>Input × Gradient</td><td>-0.034 [-0.093, +0.031] (n=30)</td><td>+0.332 [+0.268, +0.403] (n=30)</td></tr>
<tr><td>Whisper large-v3</td><td>SmoothGrad</td><td>-0.004 [-0.057, +0.050] (n=30)</td><td>+0.361 [+0.294, +0.437] (n=30)</td></tr>
<tr><td>Whisper large-v3</td><td>Grad-CAM</td><td>+0.001 [-0.041, +0.043] (n=27)</td><td>+0.697 [+0.627, +0.757] (n=27)</td></tr>
<tr><td>Whisper large-v3</td><td>Attention Rollout</td><td>+0.078 [+0.011, +0.147] (n=30)</td><td>+0.848 [+0.779, +0.917] (n=30)</td></tr>
</tbody></table></div>

<details><summary>CSJ Transformer の新30組・10段階SNR別内訳（声優勢度↔寄与 ρ ／ Reazon ΔCER）</summary><h5>声の優勢度 q と寄与度の順位相関 ρ（−15〜+30 dB）</h5><div class='table-wrap'><table><thead><tr><th>手法</th><th>-15 dB</th><th>-10 dB</th><th>-5 dB</th><th>0 dB</th><th>+5 dB</th><th>+10 dB</th><th>+15 dB</th><th>+20 dB</th><th>+25 dB</th><th>+30 dB</th></tr></thead><tbody>
<tr><td>絶対IG</td><td>0.254</td><td>0.362</td><td>0.427</td><td>0.448</td><td>0.439</td><td>0.377</td><td>0.399</td><td>0.446</td><td>0.469</td><td>0.485</td></tr>
<tr><td>正IG</td><td>0.272</td><td>0.383</td><td>0.442</td><td>0.469</td><td>0.467</td><td>0.416</td><td>0.437</td><td>0.473</td><td>0.493</td><td>0.509</td></tr>
<tr><td>Occlusion</td><td>0.138</td><td>0.207</td><td>0.264</td><td>0.315</td><td>0.348</td><td>0.315</td><td>0.288</td><td>0.260</td><td>0.197</td><td>0.196</td></tr>
<tr><td>Permutation SHAP</td><td>0.338</td><td>0.428</td><td>0.568</td><td>0.658</td><td>0.671</td><td>0.661</td><td>0.643</td><td>0.606</td><td>0.564</td><td>0.510</td></tr>
<tr><td>LIME</td><td>0.201</td><td>0.272</td><td>0.371</td><td>0.497</td><td>0.501</td><td>0.479</td><td>0.472</td><td>0.458</td><td>0.432</td><td>0.403</td></tr>
<tr><td>Saliency</td><td>0.416</td><td>0.383</td><td>0.360</td><td>0.198</td><td>0.103</td><td>0.109</td><td>0.093</td><td>0.097</td><td>0.113</td><td>0.136</td></tr>
<tr><td>Input × Gradient</td><td>0.252</td><td>0.187</td><td>0.182</td><td>0.022</td><td>-0.082</td><td>-0.127</td><td>-0.196</td><td>-0.195</td><td>-0.188</td><td>-0.165</td></tr>
<tr><td>SmoothGrad</td><td>0.446</td><td>0.448</td><td>0.420</td><td>0.278</td><td>0.181</td><td>0.182</td><td>0.184</td><td>0.206</td><td>0.199</td><td>0.204</td></tr>
<tr><td>Grad-CAM</td><td>0.110</td><td>0.101</td><td>0.011</td><td>0.114</td><td>0.313</td><td>0.394</td><td>0.361</td><td>0.373</td><td>0.246</td><td>0.279</td></tr>
<tr><td>Attention Rollout</td><td>0.015</td><td>0.037</td><td>0.090</td><td>0.157</td><td>0.212</td><td>0.177</td><td>0.163</td><td>0.097</td><td>0.023</td><td>-0.013</td></tr>
</tbody></table></div><h5>独立評価器 Reazon の ΔCER (pp, −15〜+30 dB)</h5><div class='table-wrap'><table><thead><tr><th>手法</th><th>-15 dB</th><th>-10 dB</th><th>-5 dB</th><th>0 dB</th><th>+5 dB</th><th>+10 dB</th><th>+15 dB</th><th>+20 dB</th><th>+25 dB</th><th>+30 dB</th></tr></thead><tbody>
<tr><td>絶対IG</td><td>-4.51</td><td>-4.81</td><td>-1.52</td><td>-0.29</td><td>+2.94</td><td>+0.25</td><td>+0.66</td><td>+0.20</td><td>-0.54</td><td>-0.15</td></tr>
<tr><td>正IG</td><td>-6.04</td><td>-0.23</td><td>+7.18</td><td>+8.90</td><td>+6.65</td><td>+3.65</td><td>+4.68</td><td>+3.20</td><td>+2.72</td><td>+2.94</td></tr>
<tr><td>Occlusion</td><td>-1.03</td><td>+0.92</td><td>+8.24</td><td>+9.82</td><td>+10.37</td><td>+9.44</td><td>+9.05</td><td>+7.95</td><td>+8.78</td><td>+8.27</td></tr>
<tr><td>Permutation SHAP</td><td>-0.22</td><td>-0.04</td><td>+7.31</td><td>+8.50</td><td>+6.93</td><td>+4.37</td><td>+3.55</td><td>+3.26</td><td>+1.36</td><td>+3.29</td></tr>
<tr><td>LIME</td><td>+0.05</td><td>+1.51</td><td>+5.42</td><td>+8.65</td><td>+11.88</td><td>+8.73</td><td>+5.90</td><td>+3.77</td><td>+4.60</td><td>+3.96</td></tr>
<tr><td>Saliency</td><td>-0.30</td><td>-0.02</td><td>+8.72</td><td>+15.31</td><td>+13.96</td><td>+15.33</td><td>+14.32</td><td>+13.15</td><td>+9.93</td><td>+8.43</td></tr>
<tr><td>Input × Gradient</td><td>-2.20</td><td>+4.16</td><td>+14.28</td><td>+20.92</td><td>+24.93</td><td>+27.84</td><td>+21.71</td><td>+19.81</td><td>+18.45</td><td>+18.96</td></tr>
<tr><td>SmoothGrad</td><td>-0.94</td><td>+0.29</td><td>+6.09</td><td>+16.14</td><td>+11.75</td><td>+13.85</td><td>+14.87</td><td>+12.17</td><td>+8.08</td><td>+6.86</td></tr>
<tr><td>Grad-CAM</td><td>-1.44</td><td>-3.12</td><td>+6.72</td><td>+9.32</td><td>+12.00</td><td>+10.64</td><td>+9.83</td><td>+9.21</td><td>+9.46</td><td>+8.40</td></tr>
<tr><td>Attention Rollout</td><td>-1.31</td><td>-0.26</td><td>+7.67</td><td>+8.91</td><td>+8.95</td><td>+8.19</td><td>+10.55</td><td>+11.27</td><td>+10.11</td><td>+10.59</td></tr>
</tbody></table></div></details>

<details><summary>CSJ Conformer の新30組・10段階SNR別内訳（声優勢度↔寄与 ρ ／ Reazon ΔCER）</summary><h5>声の優勢度 q と寄与度の順位相関 ρ（−15〜+30 dB）</h5><div class='table-wrap'><table><thead><tr><th>手法</th><th>-15 dB</th><th>-10 dB</th><th>-5 dB</th><th>0 dB</th><th>+5 dB</th><th>+10 dB</th><th>+15 dB</th><th>+20 dB</th><th>+25 dB</th><th>+30 dB</th></tr></thead><tbody>
<tr><td>絶対IG</td><td>0.228</td><td>0.260</td><td>0.346</td><td>0.391</td><td>0.335</td><td>0.330</td><td>0.368</td><td>0.466</td><td>0.514</td><td>0.517</td></tr>
<tr><td>正IG</td><td>0.239</td><td>0.277</td><td>0.368</td><td>0.434</td><td>0.376</td><td>0.386</td><td>0.427</td><td>0.513</td><td>0.550</td><td>0.548</td></tr>
<tr><td>Occlusion</td><td>0.110</td><td>0.155</td><td>0.132</td><td>0.200</td><td>0.201</td><td>0.216</td><td>0.165</td><td>0.155</td><td>0.149</td><td>0.138</td></tr>
<tr><td>Permutation SHAP</td><td>0.335</td><td>0.399</td><td>0.550</td><td>0.597</td><td>0.626</td><td>0.648</td><td>0.655</td><td>0.629</td><td>0.610</td><td>0.581</td></tr>
<tr><td>LIME</td><td>0.226</td><td>0.214</td><td>0.280</td><td>0.387</td><td>0.377</td><td>0.433</td><td>0.444</td><td>0.414</td><td>0.396</td><td>0.380</td></tr>
<tr><td>Saliency</td><td>0.437</td><td>0.346</td><td>0.368</td><td>0.209</td><td>0.090</td><td>0.071</td><td>0.030</td><td>0.057</td><td>0.106</td><td>0.140</td></tr>
<tr><td>Input × Gradient</td><td>0.226</td><td>0.146</td><td>0.142</td><td>-0.006</td><td>-0.173</td><td>-0.171</td><td>-0.217</td><td>-0.204</td><td>-0.201</td><td>-0.201</td></tr>
<tr><td>SmoothGrad</td><td>0.482</td><td>0.457</td><td>0.448</td><td>0.331</td><td>0.182</td><td>0.152</td><td>0.110</td><td>0.152</td><td>0.180</td><td>0.172</td></tr>
<tr><td>Grad-CAM</td><td>-0.011</td><td>0.043</td><td>0.243</td><td>0.439</td><td>0.550</td><td>0.400</td><td>0.277</td><td>0.499</td><td>0.310</td><td>0.226</td></tr>
<tr><td>Attention Rollout</td><td>-0.105</td><td>0.003</td><td>0.058</td><td>0.146</td><td>0.196</td><td>0.185</td><td>0.170</td><td>0.058</td><td>0.033</td><td>0.011</td></tr>
</tbody></table></div><h5>独立評価器 Reazon の ΔCER (pp, −15〜+30 dB)</h5><div class='table-wrap'><table><thead><tr><th>手法</th><th>-15 dB</th><th>-10 dB</th><th>-5 dB</th><th>0 dB</th><th>+5 dB</th><th>+10 dB</th><th>+15 dB</th><th>+20 dB</th><th>+25 dB</th><th>+30 dB</th></tr></thead><tbody>
<tr><td>絶対IG</td><td>-4.40</td><td>-8.04</td><td>-1.76</td><td>+1.00</td><td>+2.70</td><td>-0.01</td><td>+0.62</td><td>-0.02</td><td>+0.55</td><td>-0.42</td></tr>
<tr><td>正IG</td><td>-4.02</td><td>-2.09</td><td>+8.39</td><td>+11.74</td><td>+7.40</td><td>+3.11</td><td>+5.29</td><td>+2.49</td><td>+2.64</td><td>+1.59</td></tr>
<tr><td>Occlusion</td><td>-0.64</td><td>+0.49</td><td>+7.76</td><td>+16.06</td><td>+13.72</td><td>+8.35</td><td>+9.49</td><td>+12.57</td><td>+8.54</td><td>+9.08</td></tr>
<tr><td>Permutation SHAP</td><td>-0.33</td><td>-2.16</td><td>+8.77</td><td>+8.71</td><td>+9.09</td><td>+4.74</td><td>+2.90</td><td>+1.88</td><td>+1.83</td><td>+1.61</td></tr>
<tr><td>LIME</td><td>-0.88</td><td>-2.42</td><td>+10.68</td><td>+10.34</td><td>+11.39</td><td>+6.50</td><td>+6.13</td><td>+6.15</td><td>+6.59</td><td>+5.24</td></tr>
<tr><td>Saliency</td><td>-2.97</td><td>-2.37</td><td>+5.82</td><td>+12.47</td><td>+12.76</td><td>+11.21</td><td>+14.16</td><td>+14.99</td><td>+10.64</td><td>+10.78</td></tr>
<tr><td>Input × Gradient</td><td>-2.22</td><td>-0.28</td><td>+13.72</td><td>+21.56</td><td>+19.62</td><td>+21.61</td><td>+21.97</td><td>+19.58</td><td>+16.78</td><td>+15.65</td></tr>
<tr><td>SmoothGrad</td><td>-3.08</td><td>-3.36</td><td>+9.41</td><td>+7.22</td><td>+11.52</td><td>+12.85</td><td>+12.50</td><td>+14.28</td><td>+11.74</td><td>+9.08</td></tr>
<tr><td>Grad-CAM</td><td>-2.04</td><td>-3.97</td><td>+12.71</td><td>+8.97</td><td>+8.91</td><td>+9.06</td><td>+10.03</td><td>+8.51</td><td>+9.88</td><td>+8.27</td></tr>
<tr><td>Attention Rollout</td><td>-2.13</td><td>-5.15</td><td>+6.62</td><td>+6.09</td><td>+8.04</td><td>+7.16</td><td>+7.34</td><td>+7.71</td><td>+6.69</td><td>+5.92</td></tr>
</tbody></table></div></details>

<details><summary>LaboroTV Conformer の新30組・10段階SNR別内訳（声優勢度↔寄与 ρ ／ Reazon ΔCER）</summary><h5>声の優勢度 q と寄与度の順位相関 ρ（−15〜+30 dB）</h5><div class='table-wrap'><table><thead><tr><th>手法</th><th>-15 dB</th><th>-10 dB</th><th>-5 dB</th><th>0 dB</th><th>+5 dB</th><th>+10 dB</th><th>+15 dB</th><th>+20 dB</th><th>+25 dB</th><th>+30 dB</th></tr></thead><tbody>
<tr><td>絶対IG</td><td>0.325</td><td>0.482</td><td>0.548</td><td>0.557</td><td>0.575</td><td>0.614</td><td>0.628</td><td>0.650</td><td>0.629</td><td>0.629</td></tr>
<tr><td>正IG</td><td>0.357</td><td>0.514</td><td>0.576</td><td>0.586</td><td>0.604</td><td>0.644</td><td>0.658</td><td>0.667</td><td>0.646</td><td>0.641</td></tr>
<tr><td>Occlusion</td><td>0.289</td><td>0.340</td><td>0.424</td><td>0.442</td><td>0.395</td><td>0.341</td><td>0.315</td><td>0.266</td><td>0.238</td><td>0.219</td></tr>
<tr><td>Permutation SHAP</td><td>0.262</td><td>0.417</td><td>0.608</td><td>0.687</td><td>0.713</td><td>0.695</td><td>0.677</td><td>0.652</td><td>0.614</td><td>0.596</td></tr>
<tr><td>LIME</td><td>0.351</td><td>0.408</td><td>0.526</td><td>0.599</td><td>0.586</td><td>0.534</td><td>0.477</td><td>0.450</td><td>0.400</td><td>0.383</td></tr>
<tr><td>Saliency</td><td>0.421</td><td>0.393</td><td>0.270</td><td>0.224</td><td>0.227</td><td>0.278</td><td>0.327</td><td>0.347</td><td>0.390</td><td>0.380</td></tr>
<tr><td>Input × Gradient</td><td>0.241</td><td>0.225</td><td>0.087</td><td>-0.002</td><td>-0.002</td><td>-0.018</td><td>-0.029</td><td>-0.029</td><td>-0.028</td><td>-0.059</td></tr>
<tr><td>SmoothGrad</td><td>0.425</td><td>0.413</td><td>0.349</td><td>0.297</td><td>0.286</td><td>0.335</td><td>0.388</td><td>0.420</td><td>0.427</td><td>0.439</td></tr>
<tr><td>Grad-CAM</td><td>0.179</td><td>0.345</td><td>0.463</td><td>0.448</td><td>0.488</td><td>0.426</td><td>0.223</td><td>0.162</td><td>0.324</td><td>0.289</td></tr>
<tr><td>Attention Rollout</td><td>0.115</td><td>0.405</td><td>0.537</td><td>0.440</td><td>0.398</td><td>0.348</td><td>0.319</td><td>0.293</td><td>0.291</td><td>0.293</td></tr>
</tbody></table></div><h5>独立評価器 Reazon の ΔCER (pp, −15〜+30 dB)</h5><div class='table-wrap'><table><thead><tr><th>手法</th><th>-15 dB</th><th>-10 dB</th><th>-5 dB</th><th>0 dB</th><th>+5 dB</th><th>+10 dB</th><th>+15 dB</th><th>+20 dB</th><th>+25 dB</th><th>+30 dB</th></tr></thead><tbody>
<tr><td>絶対IG</td><td>-5.77</td><td>-7.24</td><td>-6.21</td><td>-3.98</td><td>+0.58</td><td>-1.42</td><td>+0.02</td><td>-0.30</td><td>-0.42</td><td>-0.30</td></tr>
<tr><td>正IG</td><td>-8.61</td><td>-16.63</td><td>-11.21</td><td>-8.38</td><td>-1.99</td><td>-0.07</td><td>+2.47</td><td>+1.50</td><td>+1.72</td><td>+1.46</td></tr>
<tr><td>Occlusion</td><td>-1.28</td><td>+3.71</td><td>+8.84</td><td>+10.06</td><td>+11.08</td><td>+10.82</td><td>+8.28</td><td>+10.19</td><td>+6.47</td><td>+6.95</td></tr>
<tr><td>Permutation SHAP</td><td>-1.12</td><td>-0.27</td><td>+5.52</td><td>+9.82</td><td>+6.16</td><td>+5.18</td><td>+4.37</td><td>+3.79</td><td>+2.42</td><td>+2.67</td></tr>
<tr><td>LIME</td><td>+0.09</td><td>+0.68</td><td>+6.20</td><td>+6.01</td><td>+9.33</td><td>+6.06</td><td>+4.79</td><td>+5.19</td><td>+2.35</td><td>+4.28</td></tr>
<tr><td>Saliency</td><td>-1.13</td><td>-4.51</td><td>+7.35</td><td>+10.75</td><td>+10.05</td><td>+5.47</td><td>+6.12</td><td>+7.57</td><td>+4.20</td><td>+4.98</td></tr>
<tr><td>Input × Gradient</td><td>-2.87</td><td>-0.51</td><td>+9.88</td><td>+20.22</td><td>+21.28</td><td>+16.91</td><td>+22.17</td><td>+15.02</td><td>+13.44</td><td>+18.89</td></tr>
<tr><td>SmoothGrad</td><td>-3.09</td><td>-1.98</td><td>+8.30</td><td>+8.49</td><td>+10.65</td><td>+7.19</td><td>+9.11</td><td>+6.54</td><td>+5.58</td><td>+4.89</td></tr>
<tr><td>Grad-CAM</td><td>-1.28</td><td>+0.67</td><td>+3.33</td><td>+5.67</td><td>+9.09</td><td>+8.64</td><td>+8.36</td><td>+11.53</td><td>+9.46</td><td>+9.49</td></tr>
<tr><td>Attention Rollout</td><td>-3.15</td><td>-2.79</td><td>+3.65</td><td>+4.24</td><td>+8.72</td><td>+6.51</td><td>+7.44</td><td>+9.13</td><td>+8.21</td><td>+8.14</td></tr>
</tbody></table></div></details>

<details><summary>Whisper large-v3 の新30組・10段階SNR別内訳（声優勢度↔寄与 ρ ／ Reazon ΔCER）</summary><h5>声の優勢度 q と寄与度の順位相関 ρ（−15〜+30 dB）</h5><div class='table-wrap'><table><thead><tr><th>手法</th><th>-15 dB</th><th>-10 dB</th><th>-5 dB</th><th>0 dB</th><th>+5 dB</th><th>+10 dB</th><th>+15 dB</th><th>+20 dB</th><th>+25 dB</th><th>+30 dB</th></tr></thead><tbody>
<tr><td>絶対IG</td><td>0.385</td><td>0.390</td><td>0.373</td><td>0.365</td><td>0.418</td><td>0.531</td><td>0.579</td><td>0.605</td><td>0.602</td><td>0.584</td></tr>
<tr><td>正IG</td><td>0.406</td><td>0.414</td><td>0.396</td><td>0.382</td><td>0.439</td><td>0.556</td><td>0.596</td><td>0.622</td><td>0.619</td><td>0.607</td></tr>
<tr><td>Occlusion</td><td>0.219</td><td>0.376</td><td>0.435</td><td>0.373</td><td>0.358</td><td>0.367</td><td>0.289</td><td>0.195</td><td>0.214</td><td>0.147</td></tr>
<tr><td>Permutation SHAP</td><td>0.320</td><td>0.551</td><td>0.668</td><td>0.688</td><td>0.710</td><td>0.678</td><td>0.640</td><td>0.588</td><td>0.554</td><td>0.542</td></tr>
<tr><td>LIME</td><td>0.307</td><td>0.517</td><td>0.612</td><td>0.582</td><td>0.549</td><td>0.489</td><td>0.411</td><td>0.369</td><td>0.349</td><td>0.330</td></tr>
<tr><td>Saliency</td><td>0.336</td><td>0.313</td><td>0.201</td><td>0.098</td><td>0.084</td><td>0.026</td><td>0.024</td><td>-0.002</td><td>0.008</td><td>0.022</td></tr>
<tr><td>Input × Gradient</td><td>0.345</td><td>0.353</td><td>0.334</td><td>0.335</td><td>0.389</td><td>0.380</td><td>0.364</td><td>0.278</td><td>0.179</td><td>0.107</td></tr>
<tr><td>SmoothGrad</td><td>0.386</td><td>0.322</td><td>0.239</td><td>0.106</td><td>0.092</td><td>0.047</td><td>0.049</td><td>0.016</td><td>0.025</td><td>0.034</td></tr>
<tr><td>Grad-CAM</td><td>0.153</td><td>0.189</td><td>0.218</td><td>0.168</td><td>0.198</td><td>0.170</td><td>0.101</td><td>0.122</td><td>0.042</td><td>0.045</td></tr>
<tr><td>Attention Rollout</td><td>0.437</td><td>0.547</td><td>0.596</td><td>0.590</td><td>0.551</td><td>0.492</td><td>0.447</td><td>0.402</td><td>0.356</td><td>0.351</td></tr>
</tbody></table></div><h5>独立評価器 Reazon の ΔCER (pp, −15〜+30 dB)</h5><div class='table-wrap'><table><thead><tr><th>手法</th><th>-15 dB</th><th>-10 dB</th><th>-5 dB</th><th>0 dB</th><th>+5 dB</th><th>+10 dB</th><th>+15 dB</th><th>+20 dB</th><th>+25 dB</th><th>+30 dB</th></tr></thead><tbody>
<tr><td>絶対IG</td><td>-2.70</td><td>-4.47</td><td>-1.30</td><td>+1.33</td><td>+1.21</td><td>+0.32</td><td>+0.82</td><td>+0.23</td><td>-0.72</td><td>-0.43</td></tr>
<tr><td>正IG</td><td>-0.94</td><td>+1.90</td><td>+4.42</td><td>+10.42</td><td>+11.83</td><td>+8.55</td><td>+3.93</td><td>+5.44</td><td>+4.17</td><td>+2.38</td></tr>
<tr><td>Occlusion</td><td>-0.61</td><td>+0.38</td><td>+8.06</td><td>+11.00</td><td>+11.61</td><td>+11.01</td><td>+6.69</td><td>+10.48</td><td>+5.92</td><td>+5.83</td></tr>
<tr><td>Permutation SHAP</td><td>-3.04</td><td>-1.45</td><td>+6.04</td><td>+10.68</td><td>+9.61</td><td>+4.28</td><td>+3.32</td><td>+1.64</td><td>+2.14</td><td>+2.35</td></tr>
<tr><td>LIME</td><td>-1.61</td><td>+0.67</td><td>+5.82</td><td>+8.54</td><td>+7.65</td><td>+8.76</td><td>+9.73</td><td>+7.66</td><td>+7.19</td><td>+8.72</td></tr>
<tr><td>Saliency</td><td>-2.00</td><td>-3.66</td><td>+6.08</td><td>+7.80</td><td>+8.68</td><td>+6.35</td><td>+2.51</td><td>+2.36</td><td>+1.32</td><td>+0.71</td></tr>
<tr><td>Input × Gradient</td><td>-1.78</td><td>+0.51</td><td>+7.61</td><td>+7.78</td><td>+7.73</td><td>+1.91</td><td>+2.95</td><td>+3.89</td><td>+1.78</td><td>+1.84</td></tr>
<tr><td>SmoothGrad</td><td>-2.85</td><td>-4.24</td><td>+5.56</td><td>+7.67</td><td>+8.84</td><td>+4.46</td><td>+2.94</td><td>+2.17</td><td>+1.19</td><td>+0.48</td></tr>
<tr><td>Grad-CAM</td><td>-0.91</td><td>+1.80</td><td>+7.14</td><td>+11.51</td><td>+12.54</td><td>+12.31</td><td>+12.63</td><td>+11.79</td><td>+13.12</td><td>+11.62</td></tr>
<tr><td>Attention Rollout</td><td>-3.84</td><td>-3.71</td><td>+3.03</td><td>+5.50</td><td>+7.78</td><td>+7.42</td><td>+6.74</td><td>+6.94</td><td>+6.55</td><td>+5.61</td></tr>
</tbody></table></div></details>

</details>

### 処理状況

<details>
<summary>実験群・生成ASR・手法ごとの件数</summary>

<div class='table-wrap'><table><thead><tr><th>群</th><th>生成ASR</th><th>手法</th><th>予定</th><th>再構成</th><th>Reazon有効</th><th>失敗</th><th>評価欠測</th><th>未処理</th><th>選定不可</th><th>品質未達</th><th>NNLS未収束</th></tr></thead><tbody>
<tr><td>dev</td><td>CSJ Transformer</td><td>絶対IG</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>72</td></tr>
<tr><td>dev</td><td>CSJ Conformer</td><td>絶対IG</td><td>72</td><td>70</td><td>70</td><td>2</td><td>0</td><td>0</td><td>0</td><td>1</td><td>70</td></tr>
<tr><td>dev</td><td>LaboroTV Conformer</td><td>絶対IG</td><td>72</td><td>62</td><td>62</td><td>10</td><td>0</td><td>0</td><td>0</td><td>1</td><td>62</td></tr>
<tr><td>dev</td><td>Whisper large-v3</td><td>絶対IG</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2</td><td>35</td></tr>
<tr><td>dev</td><td>CSJ Transformer</td><td>正IG</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>72</td></tr>
<tr><td>dev</td><td>CSJ Conformer</td><td>正IG</td><td>72</td><td>70</td><td>70</td><td>2</td><td>0</td><td>0</td><td>0</td><td>1</td><td>70</td></tr>
<tr><td>dev</td><td>LaboroTV Conformer</td><td>正IG</td><td>72</td><td>62</td><td>62</td><td>10</td><td>0</td><td>0</td><td>0</td><td>1</td><td>62</td></tr>
<tr><td>dev</td><td>Whisper large-v3</td><td>正IG</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2</td><td>39</td></tr>
<tr><td>dev</td><td>CSJ Transformer</td><td>Occlusion</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>68</td></tr>
<tr><td>dev</td><td>CSJ Conformer</td><td>Occlusion</td><td>72</td><td>70</td><td>70</td><td>2</td><td>0</td><td>0</td><td>0</td><td>0</td><td>67</td></tr>
<tr><td>dev</td><td>LaboroTV Conformer</td><td>Occlusion</td><td>72</td><td>62</td><td>62</td><td>10</td><td>0</td><td>0</td><td>0</td><td>0</td><td>57</td></tr>
<tr><td>dev</td><td>Whisper large-v3</td><td>Occlusion</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>12</td></tr>
<tr><td>dev</td><td>CSJ Transformer</td><td>Permutation SHAP</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>68</td></tr>
<tr><td>dev</td><td>CSJ Conformer</td><td>Permutation SHAP</td><td>72</td><td>70</td><td>70</td><td>2</td><td>0</td><td>0</td><td>0</td><td>0</td><td>66</td></tr>
<tr><td>dev</td><td>LaboroTV Conformer</td><td>Permutation SHAP</td><td>72</td><td>62</td><td>62</td><td>10</td><td>0</td><td>0</td><td>0</td><td>0</td><td>57</td></tr>
<tr><td>dev</td><td>Whisper large-v3</td><td>Permutation SHAP</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>9</td></tr>
<tr><td>dev</td><td>CSJ Transformer</td><td>LIME</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>68</td></tr>
<tr><td>dev</td><td>CSJ Conformer</td><td>LIME</td><td>72</td><td>70</td><td>70</td><td>2</td><td>0</td><td>0</td><td>0</td><td>0</td><td>65</td></tr>
<tr><td>dev</td><td>LaboroTV Conformer</td><td>LIME</td><td>72</td><td>62</td><td>62</td><td>10</td><td>0</td><td>0</td><td>0</td><td>7</td><td>58</td></tr>
<tr><td>dev</td><td>Whisper large-v3</td><td>LIME</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>10</td><td>15</td></tr>
<tr><td>dev</td><td>CSJ Transformer</td><td>Saliency</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>67</td></tr>
<tr><td>dev</td><td>CSJ Conformer</td><td>Saliency</td><td>72</td><td>70</td><td>70</td><td>2</td><td>0</td><td>0</td><td>0</td><td>0</td><td>66</td></tr>
<tr><td>dev</td><td>LaboroTV Conformer</td><td>Saliency</td><td>72</td><td>62</td><td>62</td><td>10</td><td>0</td><td>0</td><td>0</td><td>0</td><td>56</td></tr>
<tr><td>dev</td><td>Whisper large-v3</td><td>Saliency</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>8</td></tr>
<tr><td>dev</td><td>CSJ Transformer</td><td>Input × Gradient</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>68</td></tr>
<tr><td>dev</td><td>CSJ Conformer</td><td>Input × Gradient</td><td>72</td><td>70</td><td>70</td><td>2</td><td>0</td><td>0</td><td>0</td><td>0</td><td>66</td></tr>
<tr><td>dev</td><td>LaboroTV Conformer</td><td>Input × Gradient</td><td>72</td><td>62</td><td>62</td><td>10</td><td>0</td><td>0</td><td>0</td><td>0</td><td>57</td></tr>
<tr><td>dev</td><td>Whisper large-v3</td><td>Input × Gradient</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>9</td></tr>
<tr><td>dev</td><td>CSJ Transformer</td><td>SmoothGrad</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>68</td></tr>
<tr><td>dev</td><td>CSJ Conformer</td><td>SmoothGrad</td><td>72</td><td>70</td><td>70</td><td>2</td><td>0</td><td>0</td><td>0</td><td>0</td><td>67</td></tr>
<tr><td>dev</td><td>LaboroTV Conformer</td><td>SmoothGrad</td><td>72</td><td>62</td><td>62</td><td>10</td><td>0</td><td>0</td><td>0</td><td>0</td><td>58</td></tr>
<tr><td>dev</td><td>Whisper large-v3</td><td>SmoothGrad</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>6</td></tr>
<tr><td>dev</td><td>CSJ Transformer</td><td>Grad-CAM</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>67</td></tr>
<tr><td>dev</td><td>CSJ Conformer</td><td>Grad-CAM</td><td>72</td><td>62</td><td>62</td><td>10</td><td>0</td><td>0</td><td>0</td><td>0</td><td>58</td></tr>
<tr><td>dev</td><td>LaboroTV Conformer</td><td>Grad-CAM</td><td>72</td><td>61</td><td>61</td><td>11</td><td>0</td><td>0</td><td>0</td><td>0</td><td>55</td></tr>
<tr><td>dev</td><td>Whisper large-v3</td><td>Grad-CAM</td><td>72</td><td>71</td><td>71</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr>
<tr><td>dev</td><td>CSJ Transformer</td><td>Attention Rollout</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>64</td></tr>
<tr><td>dev</td><td>CSJ Conformer</td><td>Attention Rollout</td><td>72</td><td>70</td><td>70</td><td>2</td><td>0</td><td>0</td><td>0</td><td>0</td><td>62</td></tr>
<tr><td>dev</td><td>LaboroTV Conformer</td><td>Attention Rollout</td><td>72</td><td>62</td><td>62</td><td>10</td><td>0</td><td>0</td><td>0</td><td>0</td><td>57</td></tr>
<tr><td>dev</td><td>Whisper large-v3</td><td>Attention Rollout</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td></tr>
<tr><td>dev</td><td>CSJ Transformer</td><td>全保持NNLS</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>66</td></tr>
<tr><td>dev</td><td>CSJ Conformer</td><td>全保持NNLS</td><td>72</td><td>70</td><td>70</td><td>2</td><td>0</td><td>0</td><td>0</td><td>0</td><td>64</td></tr>
<tr><td>dev</td><td>LaboroTV Conformer</td><td>全保持NNLS</td><td>72</td><td>62</td><td>62</td><td>10</td><td>0</td><td>0</td><td>0</td><td>0</td><td>57</td></tr>
<tr><td>dev</td><td>Whisper large-v3</td><td>全保持NNLS</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr>
<tr><td>dev</td><td>CSJ Transformer</td><td>絶対IG同面積 Energy</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>70</td></tr>
<tr><td>dev</td><td>CSJ Conformer</td><td>絶対IG同面積 Energy</td><td>72</td><td>70</td><td>70</td><td>2</td><td>0</td><td>0</td><td>0</td><td>0</td><td>68</td></tr>
<tr><td>dev</td><td>LaboroTV Conformer</td><td>絶対IG同面積 Energy</td><td>72</td><td>62</td><td>62</td><td>10</td><td>0</td><td>0</td><td>0</td><td>0</td><td>60</td></tr>
<tr><td>dev</td><td>Whisper large-v3</td><td>絶対IG同面積 Energy</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>32</td></tr>
<tr><td>dev</td><td>CSJ Transformer</td><td>絶対IG同面積 Random</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>72</td></tr>
<tr><td>dev</td><td>CSJ Conformer</td><td>絶対IG同面積 Random</td><td>72</td><td>70</td><td>70</td><td>2</td><td>0</td><td>0</td><td>0</td><td>0</td><td>70</td></tr>
<tr><td>dev</td><td>LaboroTV Conformer</td><td>絶対IG同面積 Random</td><td>72</td><td>62</td><td>62</td><td>10</td><td>0</td><td>0</td><td>0</td><td>0</td><td>62</td></tr>
<tr><td>dev</td><td>Whisper large-v3</td><td>絶対IG同面積 Random</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>52</td></tr>
<tr><td>dev</td><td>CSJ Transformer</td><td>正IG同面積 Energy</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>72</td></tr>
<tr><td>dev</td><td>CSJ Conformer</td><td>正IG同面積 Energy</td><td>72</td><td>70</td><td>70</td><td>2</td><td>0</td><td>0</td><td>0</td><td>0</td><td>70</td></tr>
<tr><td>dev</td><td>LaboroTV Conformer</td><td>正IG同面積 Energy</td><td>72</td><td>62</td><td>62</td><td>10</td><td>0</td><td>0</td><td>0</td><td>0</td><td>62</td></tr>
<tr><td>dev</td><td>Whisper large-v3</td><td>正IG同面積 Energy</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>51</td></tr>
<tr><td>dev</td><td>CSJ Transformer</td><td>正IG同面積 Random</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>70</td></tr>
<tr><td>dev</td><td>CSJ Conformer</td><td>正IG同面積 Random</td><td>72</td><td>70</td><td>70</td><td>2</td><td>0</td><td>0</td><td>0</td><td>0</td><td>70</td></tr>
<tr><td>dev</td><td>LaboroTV Conformer</td><td>正IG同面積 Random</td><td>72</td><td>62</td><td>62</td><td>10</td><td>0</td><td>0</td><td>0</td><td>0</td><td>60</td></tr>
<tr><td>dev</td><td>Whisper large-v3</td><td>正IG同面積 Random</td><td>72</td><td>72</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>57</td></tr>
<tr><td>confirm</td><td>CSJ Transformer</td><td>絶対IG</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>360</td></tr>
<tr><td>confirm</td><td>CSJ Conformer</td><td>絶対IG</td><td>360</td><td>317</td><td>317</td><td>43</td><td>0</td><td>0</td><td>0</td><td>0</td><td>317</td></tr>
<tr><td>confirm</td><td>LaboroTV Conformer</td><td>絶対IG</td><td>360</td><td>306</td><td>306</td><td>54</td><td>0</td><td>0</td><td>0</td><td>1</td><td>306</td></tr>
<tr><td>confirm</td><td>Whisper large-v3</td><td>絶対IG</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>25</td><td>160</td></tr>
<tr><td>confirm</td><td>CSJ Transformer</td><td>正IG</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>360</td></tr>
<tr><td>confirm</td><td>CSJ Conformer</td><td>正IG</td><td>360</td><td>317</td><td>317</td><td>43</td><td>0</td><td>0</td><td>0</td><td>0</td><td>317</td></tr>
<tr><td>confirm</td><td>LaboroTV Conformer</td><td>正IG</td><td>360</td><td>306</td><td>306</td><td>54</td><td>0</td><td>0</td><td>0</td><td>1</td><td>306</td></tr>
<tr><td>confirm</td><td>Whisper large-v3</td><td>正IG</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>25</td><td>171</td></tr>
<tr><td>confirm</td><td>CSJ Transformer</td><td>Occlusion</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>336</td></tr>
<tr><td>confirm</td><td>CSJ Conformer</td><td>Occlusion</td><td>360</td><td>317</td><td>317</td><td>43</td><td>0</td><td>0</td><td>0</td><td>0</td><td>298</td></tr>
<tr><td>confirm</td><td>LaboroTV Conformer</td><td>Occlusion</td><td>360</td><td>306</td><td>306</td><td>54</td><td>0</td><td>0</td><td>0</td><td>0</td><td>292</td></tr>
<tr><td>confirm</td><td>Whisper large-v3</td><td>Occlusion</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>54</td></tr>
<tr><td>confirm</td><td>CSJ Transformer</td><td>Permutation SHAP</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>342</td></tr>
<tr><td>confirm</td><td>CSJ Conformer</td><td>Permutation SHAP</td><td>360</td><td>317</td><td>317</td><td>43</td><td>0</td><td>0</td><td>0</td><td>0</td><td>303</td></tr>
<tr><td>confirm</td><td>LaboroTV Conformer</td><td>Permutation SHAP</td><td>360</td><td>306</td><td>306</td><td>54</td><td>0</td><td>0</td><td>0</td><td>0</td><td>294</td></tr>
<tr><td>confirm</td><td>Whisper large-v3</td><td>Permutation SHAP</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>54</td></tr>
<tr><td>confirm</td><td>CSJ Transformer</td><td>LIME</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>342</td></tr>
<tr><td>confirm</td><td>CSJ Conformer</td><td>LIME</td><td>360</td><td>317</td><td>317</td><td>43</td><td>0</td><td>0</td><td>0</td><td>2</td><td>301</td></tr>
<tr><td>confirm</td><td>LaboroTV Conformer</td><td>LIME</td><td>360</td><td>306</td><td>306</td><td>54</td><td>0</td><td>0</td><td>0</td><td>26</td><td>292</td></tr>
<tr><td>confirm</td><td>Whisper large-v3</td><td>LIME</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>23</td><td>54</td></tr>
<tr><td>confirm</td><td>CSJ Transformer</td><td>Saliency</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>334</td></tr>
<tr><td>confirm</td><td>CSJ Conformer</td><td>Saliency</td><td>360</td><td>317</td><td>317</td><td>43</td><td>0</td><td>0</td><td>0</td><td>0</td><td>295</td></tr>
<tr><td>confirm</td><td>LaboroTV Conformer</td><td>Saliency</td><td>360</td><td>306</td><td>306</td><td>54</td><td>0</td><td>0</td><td>0</td><td>0</td><td>289</td></tr>
<tr><td>confirm</td><td>Whisper large-v3</td><td>Saliency</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>42</td></tr>
<tr><td>confirm</td><td>CSJ Transformer</td><td>Input × Gradient</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>328</td></tr>
<tr><td>confirm</td><td>CSJ Conformer</td><td>Input × Gradient</td><td>360</td><td>317</td><td>317</td><td>43</td><td>0</td><td>0</td><td>0</td><td>0</td><td>292</td></tr>
<tr><td>confirm</td><td>LaboroTV Conformer</td><td>Input × Gradient</td><td>360</td><td>306</td><td>306</td><td>54</td><td>0</td><td>0</td><td>0</td><td>0</td><td>286</td></tr>
<tr><td>confirm</td><td>Whisper large-v3</td><td>Input × Gradient</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>46</td></tr>
<tr><td>confirm</td><td>CSJ Transformer</td><td>SmoothGrad</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>340</td></tr>
<tr><td>confirm</td><td>CSJ Conformer</td><td>SmoothGrad</td><td>360</td><td>317</td><td>317</td><td>43</td><td>0</td><td>0</td><td>0</td><td>0</td><td>298</td></tr>
<tr><td>confirm</td><td>LaboroTV Conformer</td><td>SmoothGrad</td><td>360</td><td>306</td><td>306</td><td>54</td><td>0</td><td>0</td><td>0</td><td>0</td><td>289</td></tr>
<tr><td>confirm</td><td>Whisper large-v3</td><td>SmoothGrad</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>44</td></tr>
<tr><td>confirm</td><td>CSJ Transformer</td><td>Grad-CAM</td><td>360</td><td>352</td><td>352</td><td>8</td><td>0</td><td>0</td><td>0</td><td>0</td><td>307</td></tr>
<tr><td>confirm</td><td>CSJ Conformer</td><td>Grad-CAM</td><td>360</td><td>288</td><td>288</td><td>72</td><td>0</td><td>0</td><td>0</td><td>0</td><td>258</td></tr>
<tr><td>confirm</td><td>LaboroTV Conformer</td><td>Grad-CAM</td><td>360</td><td>305</td><td>305</td><td>55</td><td>0</td><td>0</td><td>0</td><td>0</td><td>266</td></tr>
<tr><td>confirm</td><td>Whisper large-v3</td><td>Grad-CAM</td><td>360</td><td>357</td><td>357</td><td>3</td><td>0</td><td>0</td><td>0</td><td>0</td><td>3</td></tr>
<tr><td>confirm</td><td>CSJ Transformer</td><td>Attention Rollout</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>316</td></tr>
<tr><td>confirm</td><td>CSJ Conformer</td><td>Attention Rollout</td><td>360</td><td>317</td><td>317</td><td>43</td><td>0</td><td>0</td><td>0</td><td>0</td><td>282</td></tr>
<tr><td>confirm</td><td>LaboroTV Conformer</td><td>Attention Rollout</td><td>360</td><td>306</td><td>306</td><td>54</td><td>0</td><td>0</td><td>0</td><td>0</td><td>270</td></tr>
<tr><td>confirm</td><td>Whisper large-v3</td><td>Attention Rollout</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>3</td></tr>
<tr><td>confirm</td><td>CSJ Transformer</td><td>全保持NNLS</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>316</td></tr>
<tr><td>confirm</td><td>CSJ Conformer</td><td>全保持NNLS</td><td>360</td><td>317</td><td>317</td><td>43</td><td>0</td><td>0</td><td>0</td><td>0</td><td>281</td></tr>
<tr><td>confirm</td><td>LaboroTV Conformer</td><td>全保持NNLS</td><td>360</td><td>306</td><td>306</td><td>54</td><td>0</td><td>0</td><td>0</td><td>0</td><td>270</td></tr>
<tr><td>confirm</td><td>Whisper large-v3</td><td>全保持NNLS</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>3</td></tr>
<tr><td>confirm</td><td>CSJ Transformer</td><td>絶対IG同面積 Energy</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>346</td></tr>
<tr><td>confirm</td><td>CSJ Conformer</td><td>絶対IG同面積 Energy</td><td>360</td><td>317</td><td>317</td><td>43</td><td>0</td><td>0</td><td>0</td><td>0</td><td>304</td></tr>
<tr><td>confirm</td><td>LaboroTV Conformer</td><td>絶対IG同面積 Energy</td><td>360</td><td>306</td><td>306</td><td>54</td><td>0</td><td>0</td><td>0</td><td>0</td><td>296</td></tr>
<tr><td>confirm</td><td>Whisper large-v3</td><td>絶対IG同面積 Energy</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>161</td></tr>
<tr><td>confirm</td><td>CSJ Transformer</td><td>絶対IG同面積 Random</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>360</td></tr>
<tr><td>confirm</td><td>CSJ Conformer</td><td>絶対IG同面積 Random</td><td>360</td><td>317</td><td>317</td><td>43</td><td>0</td><td>0</td><td>0</td><td>0</td><td>317</td></tr>
<tr><td>confirm</td><td>LaboroTV Conformer</td><td>絶対IG同面積 Random</td><td>360</td><td>306</td><td>306</td><td>54</td><td>0</td><td>0</td><td>0</td><td>0</td><td>306</td></tr>
<tr><td>confirm</td><td>Whisper large-v3</td><td>絶対IG同面積 Random</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>276</td></tr>
<tr><td>confirm</td><td>CSJ Transformer</td><td>正IG同面積 Energy</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>360</td></tr>
<tr><td>confirm</td><td>CSJ Conformer</td><td>正IG同面積 Energy</td><td>360</td><td>317</td><td>317</td><td>43</td><td>0</td><td>0</td><td>0</td><td>0</td><td>317</td></tr>
<tr><td>confirm</td><td>LaboroTV Conformer</td><td>正IG同面積 Energy</td><td>360</td><td>306</td><td>306</td><td>54</td><td>0</td><td>0</td><td>0</td><td>0</td><td>306</td></tr>
<tr><td>confirm</td><td>Whisper large-v3</td><td>正IG同面積 Energy</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>200</td></tr>
<tr><td>confirm</td><td>CSJ Transformer</td><td>正IG同面積 Random</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>358</td></tr>
<tr><td>confirm</td><td>CSJ Conformer</td><td>正IG同面積 Random</td><td>360</td><td>317</td><td>317</td><td>43</td><td>0</td><td>0</td><td>0</td><td>0</td><td>314</td></tr>
<tr><td>confirm</td><td>LaboroTV Conformer</td><td>正IG同面積 Random</td><td>360</td><td>306</td><td>306</td><td>54</td><td>0</td><td>0</td><td>0</td><td>0</td><td>303</td></tr>
<tr><td>confirm</td><td>Whisper large-v3</td><td>正IG同面積 Random</td><td>360</td><td>360</td><td>360</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>280</td></tr>
<tr><td>old</td><td>CSJ Transformer</td><td>絶対IG</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>49</td></tr>
<tr><td>old</td><td>CSJ Conformer</td><td>絶対IG</td><td>50</td><td>41</td><td>41</td><td>9</td><td>0</td><td>0</td><td>0</td><td>1</td><td>39</td></tr>
<tr><td>old</td><td>LaboroTV Conformer</td><td>絶対IG</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>49</td></tr>
<tr><td>old</td><td>Whisper large-v3</td><td>絶対IG</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>7</td><td>18</td></tr>
<tr><td>old</td><td>CSJ Transformer</td><td>正IG</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>49</td></tr>
<tr><td>old</td><td>CSJ Conformer</td><td>正IG</td><td>50</td><td>41</td><td>41</td><td>9</td><td>0</td><td>0</td><td>0</td><td>1</td><td>39</td></tr>
<tr><td>old</td><td>LaboroTV Conformer</td><td>正IG</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>50</td></tr>
<tr><td>old</td><td>Whisper large-v3</td><td>正IG</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>7</td><td>26</td></tr>
<tr><td>old</td><td>CSJ Transformer</td><td>Occlusion</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>40</td></tr>
<tr><td>old</td><td>CSJ Conformer</td><td>Occlusion</td><td>50</td><td>41</td><td>41</td><td>9</td><td>0</td><td>0</td><td>0</td><td>0</td><td>34</td></tr>
<tr><td>old</td><td>LaboroTV Conformer</td><td>Occlusion</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>40</td></tr>
<tr><td>old</td><td>Whisper large-v3</td><td>Occlusion</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>3</td></tr>
<tr><td>old</td><td>CSJ Transformer</td><td>Permutation SHAP</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>41</td></tr>
<tr><td>old</td><td>CSJ Conformer</td><td>Permutation SHAP</td><td>50</td><td>41</td><td>41</td><td>9</td><td>0</td><td>0</td><td>0</td><td>0</td><td>36</td></tr>
<tr><td>old</td><td>LaboroTV Conformer</td><td>Permutation SHAP</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>40</td></tr>
<tr><td>old</td><td>Whisper large-v3</td><td>Permutation SHAP</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>3</td></tr>
<tr><td>old</td><td>CSJ Transformer</td><td>LIME</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>4</td><td>40</td></tr>
<tr><td>old</td><td>CSJ Conformer</td><td>LIME</td><td>50</td><td>41</td><td>41</td><td>9</td><td>0</td><td>0</td><td>0</td><td>3</td><td>36</td></tr>
<tr><td>old</td><td>LaboroTV Conformer</td><td>LIME</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>17</td><td>41</td></tr>
<tr><td>old</td><td>Whisper large-v3</td><td>LIME</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>20</td><td>3</td></tr>
<tr><td>old</td><td>CSJ Transformer</td><td>Saliency</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>40</td></tr>
<tr><td>old</td><td>CSJ Conformer</td><td>Saliency</td><td>50</td><td>41</td><td>41</td><td>9</td><td>0</td><td>0</td><td>0</td><td>0</td><td>34</td></tr>
<tr><td>old</td><td>LaboroTV Conformer</td><td>Saliency</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>41</td></tr>
<tr><td>old</td><td>Whisper large-v3</td><td>Saliency</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>3</td></tr>
<tr><td>old</td><td>CSJ Transformer</td><td>Input × Gradient</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>40</td></tr>
<tr><td>old</td><td>CSJ Conformer</td><td>Input × Gradient</td><td>50</td><td>41</td><td>41</td><td>9</td><td>0</td><td>0</td><td>0</td><td>0</td><td>34</td></tr>
<tr><td>old</td><td>LaboroTV Conformer</td><td>Input × Gradient</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>39</td></tr>
<tr><td>old</td><td>Whisper large-v3</td><td>Input × Gradient</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>3</td></tr>
<tr><td>old</td><td>CSJ Transformer</td><td>SmoothGrad</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>40</td></tr>
<tr><td>old</td><td>CSJ Conformer</td><td>SmoothGrad</td><td>50</td><td>41</td><td>41</td><td>9</td><td>0</td><td>0</td><td>0</td><td>0</td><td>35</td></tr>
<tr><td>old</td><td>LaboroTV Conformer</td><td>SmoothGrad</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>39</td></tr>
<tr><td>old</td><td>Whisper large-v3</td><td>SmoothGrad</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>3</td></tr>
<tr><td>old</td><td>CSJ Transformer</td><td>Grad-CAM</td><td>50</td><td>46</td><td>46</td><td>4</td><td>0</td><td>0</td><td>0</td><td>0</td><td>37</td></tr>
<tr><td>old</td><td>CSJ Conformer</td><td>Grad-CAM</td><td>50</td><td>37</td><td>37</td><td>13</td><td>0</td><td>0</td><td>0</td><td>0</td><td>31</td></tr>
<tr><td>old</td><td>LaboroTV Conformer</td><td>Grad-CAM</td><td>50</td><td>49</td><td>49</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>38</td></tr>
<tr><td>old</td><td>Whisper large-v3</td><td>Grad-CAM</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2</td></tr>
<tr><td>old</td><td>CSJ Transformer</td><td>Attention Rollout</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>39</td></tr>
<tr><td>old</td><td>CSJ Conformer</td><td>Attention Rollout</td><td>50</td><td>41</td><td>41</td><td>9</td><td>0</td><td>0</td><td>0</td><td>0</td><td>33</td></tr>
<tr><td>old</td><td>LaboroTV Conformer</td><td>Attention Rollout</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>39</td></tr>
<tr><td>old</td><td>Whisper large-v3</td><td>Attention Rollout</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td></tr>
<tr><td>old</td><td>CSJ Transformer</td><td>全保持NNLS</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>39</td></tr>
<tr><td>old</td><td>CSJ Conformer</td><td>全保持NNLS</td><td>50</td><td>41</td><td>41</td><td>9</td><td>0</td><td>0</td><td>0</td><td>0</td><td>33</td></tr>
<tr><td>old</td><td>LaboroTV Conformer</td><td>全保持NNLS</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>39</td></tr>
<tr><td>old</td><td>Whisper large-v3</td><td>全保持NNLS</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>2</td></tr>
<tr><td>old</td><td>CSJ Transformer</td><td>絶対IG同面積 Energy</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td></tr>
<tr><td>old</td><td>CSJ Conformer</td><td>絶対IG同面積 Energy</td><td>50</td><td>41</td><td>41</td><td>9</td><td>0</td><td>0</td><td>0</td><td>0</td><td>38</td></tr>
<tr><td>old</td><td>LaboroTV Conformer</td><td>絶対IG同面積 Energy</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>45</td></tr>
<tr><td>old</td><td>Whisper large-v3</td><td>絶対IG同面積 Energy</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>16</td></tr>
<tr><td>old</td><td>CSJ Transformer</td><td>絶対IG同面積 Random</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>48</td></tr>
<tr><td>old</td><td>CSJ Conformer</td><td>絶対IG同面積 Random</td><td>50</td><td>41</td><td>41</td><td>9</td><td>0</td><td>0</td><td>0</td><td>0</td><td>40</td></tr>
<tr><td>old</td><td>LaboroTV Conformer</td><td>絶対IG同面積 Random</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>48</td></tr>
<tr><td>old</td><td>Whisper large-v3</td><td>絶対IG同面積 Random</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>38</td></tr>
<tr><td>old</td><td>CSJ Transformer</td><td>正IG同面積 Energy</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>49</td></tr>
<tr><td>old</td><td>CSJ Conformer</td><td>正IG同面積 Energy</td><td>50</td><td>41</td><td>41</td><td>9</td><td>0</td><td>0</td><td>0</td><td>0</td><td>40</td></tr>
<tr><td>old</td><td>LaboroTV Conformer</td><td>正IG同面積 Energy</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>49</td></tr>
<tr><td>old</td><td>Whisper large-v3</td><td>正IG同面積 Energy</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>20</td></tr>
<tr><td>old</td><td>CSJ Transformer</td><td>正IG同面積 Random</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>47</td></tr>
<tr><td>old</td><td>CSJ Conformer</td><td>正IG同面積 Random</td><td>50</td><td>41</td><td>41</td><td>9</td><td>0</td><td>0</td><td>0</td><td>0</td><td>39</td></tr>
<tr><td>old</td><td>LaboroTV Conformer</td><td>正IG同面積 Random</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>47</td></tr>
<tr><td>old</td><td>Whisper large-v3</td><td>正IG同面積 Random</td><td>50</td><td>50</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>32</td></tr>
<tr><td>new</td><td>CSJ Transformer</td><td>絶対IG</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>289</td></tr>
<tr><td>new</td><td>CSJ Conformer</td><td>絶対IG</td><td>300</td><td>262</td><td>262</td><td>38</td><td>0</td><td>0</td><td>0</td><td>7</td><td>251</td></tr>
<tr><td>new</td><td>LaboroTV Conformer</td><td>絶対IG</td><td>300</td><td>292</td><td>292</td><td>8</td><td>0</td><td>0</td><td>0</td><td>10</td><td>284</td></tr>
<tr><td>new</td><td>Whisper large-v3</td><td>絶対IG</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>52</td><td>100</td></tr>
<tr><td>new</td><td>CSJ Transformer</td><td>正IG</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>289</td></tr>
<tr><td>new</td><td>CSJ Conformer</td><td>正IG</td><td>300</td><td>262</td><td>262</td><td>38</td><td>0</td><td>0</td><td>0</td><td>7</td><td>252</td></tr>
<tr><td>new</td><td>LaboroTV Conformer</td><td>正IG</td><td>300</td><td>292</td><td>292</td><td>8</td><td>0</td><td>0</td><td>0</td><td>10</td><td>282</td></tr>
<tr><td>new</td><td>Whisper large-v3</td><td>正IG</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>52</td><td>114</td></tr>
<tr><td>new</td><td>CSJ Transformer</td><td>Occlusion</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>262</td></tr>
<tr><td>new</td><td>CSJ Conformer</td><td>Occlusion</td><td>300</td><td>262</td><td>262</td><td>38</td><td>0</td><td>0</td><td>0</td><td>0</td><td>231</td></tr>
<tr><td>new</td><td>LaboroTV Conformer</td><td>Occlusion</td><td>300</td><td>292</td><td>292</td><td>8</td><td>0</td><td>0</td><td>0</td><td>0</td><td>256</td></tr>
<tr><td>new</td><td>Whisper large-v3</td><td>Occlusion</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>18</td></tr>
<tr><td>new</td><td>CSJ Transformer</td><td>Permutation SHAP</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>262</td></tr>
<tr><td>new</td><td>CSJ Conformer</td><td>Permutation SHAP</td><td>300</td><td>262</td><td>262</td><td>38</td><td>0</td><td>0</td><td>0</td><td>0</td><td>234</td></tr>
<tr><td>new</td><td>LaboroTV Conformer</td><td>Permutation SHAP</td><td>300</td><td>292</td><td>292</td><td>8</td><td>0</td><td>0</td><td>0</td><td>0</td><td>256</td></tr>
<tr><td>new</td><td>Whisper large-v3</td><td>Permutation SHAP</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>20</td></tr>
<tr><td>new</td><td>CSJ Transformer</td><td>LIME</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>9</td><td>258</td></tr>
<tr><td>new</td><td>CSJ Conformer</td><td>LIME</td><td>300</td><td>262</td><td>262</td><td>38</td><td>0</td><td>0</td><td>0</td><td>44</td><td>232</td></tr>
<tr><td>new</td><td>LaboroTV Conformer</td><td>LIME</td><td>300</td><td>292</td><td>292</td><td>8</td><td>0</td><td>0</td><td>0</td><td>98</td><td>261</td></tr>
<tr><td>new</td><td>Whisper large-v3</td><td>LIME</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>85</td><td>20</td></tr>
<tr><td>new</td><td>CSJ Transformer</td><td>Saliency</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>254</td></tr>
<tr><td>new</td><td>CSJ Conformer</td><td>Saliency</td><td>300</td><td>262</td><td>262</td><td>38</td><td>0</td><td>0</td><td>0</td><td>0</td><td>225</td></tr>
<tr><td>new</td><td>LaboroTV Conformer</td><td>Saliency</td><td>300</td><td>292</td><td>292</td><td>8</td><td>0</td><td>0</td><td>0</td><td>0</td><td>251</td></tr>
<tr><td>new</td><td>Whisper large-v3</td><td>Saliency</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>21</td></tr>
<tr><td>new</td><td>CSJ Transformer</td><td>Input × Gradient</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>253</td></tr>
<tr><td>new</td><td>CSJ Conformer</td><td>Input × Gradient</td><td>300</td><td>262</td><td>262</td><td>38</td><td>0</td><td>0</td><td>0</td><td>0</td><td>221</td></tr>
<tr><td>new</td><td>LaboroTV Conformer</td><td>Input × Gradient</td><td>300</td><td>292</td><td>292</td><td>8</td><td>0</td><td>0</td><td>0</td><td>0</td><td>241</td></tr>
<tr><td>new</td><td>Whisper large-v3</td><td>Input × Gradient</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>22</td></tr>
<tr><td>new</td><td>CSJ Transformer</td><td>SmoothGrad</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>254</td></tr>
<tr><td>new</td><td>CSJ Conformer</td><td>SmoothGrad</td><td>300</td><td>262</td><td>262</td><td>38</td><td>0</td><td>0</td><td>0</td><td>0</td><td>226</td></tr>
<tr><td>new</td><td>LaboroTV Conformer</td><td>SmoothGrad</td><td>300</td><td>292</td><td>292</td><td>8</td><td>0</td><td>0</td><td>0</td><td>0</td><td>255</td></tr>
<tr><td>new</td><td>Whisper large-v3</td><td>SmoothGrad</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>21</td></tr>
<tr><td>new</td><td>CSJ Transformer</td><td>Grad-CAM</td><td>300</td><td>279</td><td>279</td><td>21</td><td>0</td><td>0</td><td>0</td><td>0</td><td>238</td></tr>
<tr><td>new</td><td>CSJ Conformer</td><td>Grad-CAM</td><td>300</td><td>242</td><td>242</td><td>58</td><td>0</td><td>0</td><td>0</td><td>0</td><td>210</td></tr>
<tr><td>new</td><td>LaboroTV Conformer</td><td>Grad-CAM</td><td>300</td><td>280</td><td>280</td><td>20</td><td>0</td><td>0</td><td>0</td><td>0</td><td>237</td></tr>
<tr><td>new</td><td>Whisper large-v3</td><td>Grad-CAM</td><td>300</td><td>296</td><td>296</td><td>4</td><td>0</td><td>0</td><td>0</td><td>0</td><td>8</td></tr>
<tr><td>new</td><td>CSJ Transformer</td><td>Attention Rollout</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>241</td></tr>
<tr><td>new</td><td>CSJ Conformer</td><td>Attention Rollout</td><td>300</td><td>262</td><td>262</td><td>38</td><td>0</td><td>0</td><td>0</td><td>0</td><td>215</td></tr>
<tr><td>new</td><td>LaboroTV Conformer</td><td>Attention Rollout</td><td>300</td><td>292</td><td>292</td><td>8</td><td>0</td><td>0</td><td>0</td><td>0</td><td>240</td></tr>
<tr><td>new</td><td>Whisper large-v3</td><td>Attention Rollout</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>8</td></tr>
<tr><td>new</td><td>CSJ Transformer</td><td>全保持NNLS</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>242</td></tr>
<tr><td>new</td><td>CSJ Conformer</td><td>全保持NNLS</td><td>300</td><td>262</td><td>262</td><td>38</td><td>0</td><td>0</td><td>0</td><td>0</td><td>214</td></tr>
<tr><td>new</td><td>LaboroTV Conformer</td><td>全保持NNLS</td><td>300</td><td>292</td><td>292</td><td>8</td><td>0</td><td>0</td><td>0</td><td>0</td><td>240</td></tr>
<tr><td>new</td><td>Whisper large-v3</td><td>全保持NNLS</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>8</td></tr>
<tr><td>new</td><td>CSJ Transformer</td><td>絶対IG同面積 Energy</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>275</td></tr>
<tr><td>new</td><td>CSJ Conformer</td><td>絶対IG同面積 Energy</td><td>300</td><td>262</td><td>262</td><td>38</td><td>0</td><td>0</td><td>0</td><td>0</td><td>241</td></tr>
<tr><td>new</td><td>LaboroTV Conformer</td><td>絶対IG同面積 Energy</td><td>300</td><td>292</td><td>292</td><td>8</td><td>0</td><td>0</td><td>0</td><td>0</td><td>270</td></tr>
<tr><td>new</td><td>Whisper large-v3</td><td>絶対IG同面積 Energy</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>76</td></tr>
<tr><td>new</td><td>CSJ Transformer</td><td>絶対IG同面積 Random</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>288</td></tr>
<tr><td>new</td><td>CSJ Conformer</td><td>絶対IG同面積 Random</td><td>300</td><td>262</td><td>262</td><td>38</td><td>0</td><td>0</td><td>0</td><td>0</td><td>255</td></tr>
<tr><td>new</td><td>LaboroTV Conformer</td><td>絶対IG同面積 Random</td><td>300</td><td>292</td><td>292</td><td>8</td><td>0</td><td>0</td><td>0</td><td>0</td><td>283</td></tr>
<tr><td>new</td><td>Whisper large-v3</td><td>絶対IG同面積 Random</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>228</td></tr>
<tr><td>new</td><td>CSJ Transformer</td><td>正IG同面積 Energy</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>290</td></tr>
<tr><td>new</td><td>CSJ Conformer</td><td>正IG同面積 Energy</td><td>300</td><td>262</td><td>262</td><td>38</td><td>0</td><td>0</td><td>0</td><td>0</td><td>253</td></tr>
<tr><td>new</td><td>LaboroTV Conformer</td><td>正IG同面積 Energy</td><td>300</td><td>292</td><td>292</td><td>8</td><td>0</td><td>0</td><td>0</td><td>0</td><td>282</td></tr>
<tr><td>new</td><td>Whisper large-v3</td><td>正IG同面積 Energy</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>87</td></tr>
<tr><td>new</td><td>CSJ Transformer</td><td>正IG同面積 Random</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>272</td></tr>
<tr><td>new</td><td>CSJ Conformer</td><td>正IG同面積 Random</td><td>300</td><td>262</td><td>262</td><td>38</td><td>0</td><td>0</td><td>0</td><td>0</td><td>236</td></tr>
<tr><td>new</td><td>LaboroTV Conformer</td><td>正IG同面積 Random</td><td>300</td><td>292</td><td>292</td><td>8</td><td>0</td><td>0</td><td>0</td><td>0</td><td>265</td></tr>
<tr><td>new</td><td>Whisper large-v3</td><td>正IG同面積 Random</td><td>300</td><td>300</td><td>300</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>220</td></tr>
<tr><td>observe</td><td>CSJ Transformer</td><td>絶対IG</td><td>1000</td><td>1000</td><td>1000</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1000</td></tr>
<tr><td>observe</td><td>CSJ Conformer</td><td>絶対IG</td><td>1000</td><td>950</td><td>950</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>950</td></tr>
<tr><td>observe</td><td>LaboroTV Conformer</td><td>絶対IG</td><td>1000</td><td>997</td><td>997</td><td>3</td><td>0</td><td>0</td><td>0</td><td>3</td><td>997</td></tr>
<tr><td>observe</td><td>Whisper large-v3</td><td>絶対IG</td><td>1000</td><td>1000</td><td>1000</td><td>0</td><td>0</td><td>0</td><td>0</td><td>77</td><td>288</td></tr>
<tr><td>observe</td><td>CSJ Transformer</td><td>正IG</td><td>1000</td><td>1000</td><td>1000</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1000</td></tr>
<tr><td>observe</td><td>CSJ Conformer</td><td>正IG</td><td>1000</td><td>950</td><td>950</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>950</td></tr>
<tr><td>observe</td><td>LaboroTV Conformer</td><td>正IG</td><td>1000</td><td>997</td><td>997</td><td>3</td><td>0</td><td>0</td><td>0</td><td>3</td><td>997</td></tr>
<tr><td>observe</td><td>Whisper large-v3</td><td>正IG</td><td>1000</td><td>1000</td><td>1000</td><td>0</td><td>0</td><td>0</td><td>0</td><td>77</td><td>320</td></tr>
<tr><td>observe</td><td>CSJ Transformer</td><td>Occlusion</td><td>1000</td><td>1000</td><td>1000</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>989</td></tr>
<tr><td>observe</td><td>CSJ Conformer</td><td>Occlusion</td><td>1000</td><td>950</td><td>950</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>940</td></tr>
<tr><td>observe</td><td>LaboroTV Conformer</td><td>Occlusion</td><td>1000</td><td>997</td><td>997</td><td>3</td><td>0</td><td>0</td><td>0</td><td>0</td><td>988</td></tr>
<tr><td>observe</td><td>Whisper large-v3</td><td>Occlusion</td><td>1000</td><td>1000</td><td>1000</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>15</td></tr>
<tr><td>observe</td><td>CSJ Transformer</td><td>Permutation SHAP</td><td>1000</td><td>1000</td><td>1000</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>993</td></tr>
<tr><td>observe</td><td>CSJ Conformer</td><td>Permutation SHAP</td><td>1000</td><td>950</td><td>950</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>941</td></tr>
<tr><td>observe</td><td>LaboroTV Conformer</td><td>Permutation SHAP</td><td>1000</td><td>997</td><td>997</td><td>3</td><td>0</td><td>0</td><td>0</td><td>0</td><td>989</td></tr>
<tr><td>observe</td><td>Whisper large-v3</td><td>Permutation SHAP</td><td>1000</td><td>999</td><td>999</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>14</td></tr>
<tr><td>observe</td><td>CSJ Transformer</td><td>LIME</td><td>1000</td><td>1000</td><td>1000</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>992</td></tr>
<tr><td>observe</td><td>CSJ Conformer</td><td>LIME</td><td>1000</td><td>950</td><td>950</td><td>50</td><td>0</td><td>0</td><td>0</td><td>5</td><td>941</td></tr>
<tr><td>observe</td><td>LaboroTV Conformer</td><td>LIME</td><td>1000</td><td>997</td><td>997</td><td>3</td><td>0</td><td>0</td><td>0</td><td>38</td><td>990</td></tr>
<tr><td>observe</td><td>Whisper large-v3</td><td>LIME</td><td>1000</td><td>999</td><td>999</td><td>1</td><td>0</td><td>0</td><td>0</td><td>92</td><td>11</td></tr>
<tr><td>observe</td><td>CSJ Transformer</td><td>Saliency</td><td>1000</td><td>1000</td><td>1000</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>980</td></tr>
<tr><td>observe</td><td>CSJ Conformer</td><td>Saliency</td><td>1000</td><td>950</td><td>950</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>939</td></tr>
<tr><td>observe</td><td>LaboroTV Conformer</td><td>Saliency</td><td>1000</td><td>997</td><td>997</td><td>3</td><td>0</td><td>0</td><td>0</td><td>0</td><td>985</td></tr>
<tr><td>observe</td><td>Whisper large-v3</td><td>Saliency</td><td>1000</td><td>999</td><td>999</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>10</td></tr>
<tr><td>observe</td><td>CSJ Transformer</td><td>Input × Gradient</td><td>1000</td><td>1000</td><td>1000</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>969</td></tr>
<tr><td>observe</td><td>CSJ Conformer</td><td>Input × Gradient</td><td>1000</td><td>950</td><td>950</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>928</td></tr>
<tr><td>observe</td><td>LaboroTV Conformer</td><td>Input × Gradient</td><td>1000</td><td>997</td><td>997</td><td>3</td><td>0</td><td>0</td><td>0</td><td>0</td><td>972</td></tr>
<tr><td>observe</td><td>Whisper large-v3</td><td>Input × Gradient</td><td>1000</td><td>999</td><td>999</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>10</td></tr>
<tr><td>observe</td><td>CSJ Transformer</td><td>SmoothGrad</td><td>1000</td><td>1000</td><td>1000</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>983</td></tr>
<tr><td>observe</td><td>CSJ Conformer</td><td>SmoothGrad</td><td>1000</td><td>950</td><td>950</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>940</td></tr>
<tr><td>observe</td><td>LaboroTV Conformer</td><td>SmoothGrad</td><td>1000</td><td>997</td><td>997</td><td>3</td><td>0</td><td>0</td><td>0</td><td>0</td><td>985</td></tr>
<tr><td>observe</td><td>Whisper large-v3</td><td>SmoothGrad</td><td>1000</td><td>999</td><td>999</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>10</td></tr>
<tr><td>observe</td><td>CSJ Transformer</td><td>Grad-CAM</td><td>1000</td><td>990</td><td>990</td><td>10</td><td>0</td><td>0</td><td>0</td><td>0</td><td>978</td></tr>
<tr><td>observe</td><td>CSJ Conformer</td><td>Grad-CAM</td><td>1000</td><td>944</td><td>944</td><td>56</td><td>0</td><td>0</td><td>0</td><td>0</td><td>934</td></tr>
<tr><td>observe</td><td>LaboroTV Conformer</td><td>Grad-CAM</td><td>1000</td><td>995</td><td>995</td><td>5</td><td>0</td><td>0</td><td>0</td><td>0</td><td>980</td></tr>
<tr><td>observe</td><td>Whisper large-v3</td><td>Grad-CAM</td><td>1000</td><td>972</td><td>972</td><td>28</td><td>0</td><td>0</td><td>0</td><td>0</td><td>14</td></tr>
<tr><td>observe</td><td>CSJ Transformer</td><td>Attention Rollout</td><td>1000</td><td>1000</td><td>1000</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>987</td></tr>
<tr><td>observe</td><td>CSJ Conformer</td><td>Attention Rollout</td><td>1000</td><td>950</td><td>950</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>940</td></tr>
<tr><td>observe</td><td>LaboroTV Conformer</td><td>Attention Rollout</td><td>1000</td><td>997</td><td>997</td><td>3</td><td>0</td><td>0</td><td>0</td><td>0</td><td>990</td></tr>
<tr><td>observe</td><td>Whisper large-v3</td><td>Attention Rollout</td><td>1000</td><td>999</td><td>999</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>10</td></tr>
<tr><td>observe</td><td>CSJ Transformer</td><td>全保持NNLS</td><td>1000</td><td>1000</td><td>1000</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>991</td></tr>
<tr><td>observe</td><td>CSJ Conformer</td><td>全保持NNLS</td><td>1000</td><td>950</td><td>950</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>941</td></tr>
<tr><td>observe</td><td>LaboroTV Conformer</td><td>全保持NNLS</td><td>1000</td><td>997</td><td>997</td><td>3</td><td>0</td><td>0</td><td>0</td><td>0</td><td>988</td></tr>
<tr><td>observe</td><td>Whisper large-v3</td><td>全保持NNLS</td><td>1000</td><td>999</td><td>999</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>10</td></tr>
<tr><td>observe</td><td>CSJ Transformer</td><td>絶対IG同面積 Energy</td><td>1000</td><td>1000</td><td>1000</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>993</td></tr>
<tr><td>observe</td><td>CSJ Conformer</td><td>絶対IG同面積 Energy</td><td>1000</td><td>950</td><td>950</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>943</td></tr>
<tr><td>observe</td><td>LaboroTV Conformer</td><td>絶対IG同面積 Energy</td><td>1000</td><td>997</td><td>997</td><td>3</td><td>0</td><td>0</td><td>0</td><td>0</td><td>991</td></tr>
<tr><td>observe</td><td>Whisper large-v3</td><td>絶対IG同面積 Energy</td><td>1000</td><td>999</td><td>999</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>154</td></tr>
<tr><td>observe</td><td>CSJ Transformer</td><td>絶対IG同面積 Random</td><td>1000</td><td>1000</td><td>1000</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1000</td></tr>
<tr><td>observe</td><td>CSJ Conformer</td><td>絶対IG同面積 Random</td><td>1000</td><td>950</td><td>950</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>950</td></tr>
<tr><td>observe</td><td>LaboroTV Conformer</td><td>絶対IG同面積 Random</td><td>1000</td><td>997</td><td>997</td><td>3</td><td>0</td><td>0</td><td>0</td><td>0</td><td>997</td></tr>
<tr><td>observe</td><td>Whisper large-v3</td><td>絶対IG同面積 Random</td><td>1000</td><td>999</td><td>999</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>813</td></tr>
<tr><td>observe</td><td>CSJ Transformer</td><td>正IG同面積 Energy</td><td>1000</td><td>1000</td><td>1000</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1000</td></tr>
<tr><td>observe</td><td>CSJ Conformer</td><td>正IG同面積 Energy</td><td>1000</td><td>950</td><td>950</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>950</td></tr>
<tr><td>observe</td><td>LaboroTV Conformer</td><td>正IG同面積 Energy</td><td>1000</td><td>997</td><td>997</td><td>3</td><td>0</td><td>0</td><td>0</td><td>0</td><td>997</td></tr>
<tr><td>observe</td><td>Whisper large-v3</td><td>正IG同面積 Energy</td><td>1000</td><td>999</td><td>999</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>443</td></tr>
<tr><td>observe</td><td>CSJ Transformer</td><td>正IG同面積 Random</td><td>1000</td><td>1000</td><td>1000</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>994</td></tr>
<tr><td>observe</td><td>CSJ Conformer</td><td>正IG同面積 Random</td><td>1000</td><td>950</td><td>950</td><td>50</td><td>0</td><td>0</td><td>0</td><td>0</td><td>942</td></tr>
<tr><td>observe</td><td>LaboroTV Conformer</td><td>正IG同面積 Random</td><td>1000</td><td>997</td><td>997</td><td>3</td><td>0</td><td>0</td><td>0</td><td>0</td><td>987</td></tr>
<tr><td>observe</td><td>Whisper large-v3</td><td>正IG同面積 Random</td><td>1000</td><td>999</td><td>999</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>808</td></tr>
</tbody></table></div>

</details>
