# 12月12日院ゼミ v4のAppendix構成案



本編の説明を補う質疑用の13枚です。21ページの扉に続けて、22ページの目次から各論点に移動できます。23〜25ページは音声波形からメルスペクトログラムへの変換、26ページはIGの式、27ページはメルMAEの測定方法です。28ページは本編13ページの相関の手法比較、29〜31ページは本編15ページのCERの補足、32〜33ページは単語の結果です。補足の見出しは23ページから順に補足1〜12です。

追加した23〜25ページの表示文字数は、11・13ページのうち少ない方の245字（11ページ）を基準にした上限294字以内です。詳しい条件と解釈はこのページに掲載しています。

## 質疑で詳しく説明するところ

- **本編4ページ｜波形がWhisperの入力になるまで。** 23ページの図では、25 msの窓を10 msずつずらし、各窓でFFTする様子を同じ時間軸に示します。24ページでメルフィルタと対数変換、25ページで30秒への整形とメル画像の軸を確認できます。 [研究の手引き・音声表現](../../../../../ASR/whisper_ig_reconstruction/guide/audio.html)
- **本編8〜10ページ｜何に対するIGで、何を60%残すのか。** 固定する認識文、無音波形の特徴を使った基準、数値積分の残差を順に説明します。本編10ページの例は累積寄与率60%です。15ページの結果に対応する保存実装は、共通STFTの有効セル数の上位60%を選び、NNLSを通さず直接逆STFTします。26ページの式はv3のゼロ基準の表記を引き継いでいます。実験の無音特徴と式の基準の関係は研究記録を参照し、STFTの保持率は29ページを参照します。保存済み95%・97%の結果を提示するときは、分母と比較母集団を添えます。旧1,000発話のIGでは64点Gauss–Legendre求積を用い、絶対残差0.01以下または相対残差10%以下を品質基準としました。 [固定文Fとセル寄与](../../../../../ASR/whisper_ig_reconstruction/notes/research_hub/score.html)
- **本編12〜13ページ｜声の所在を捉えたと判断できる範囲。** 局所的な声の優勢度は既知の声・雑音成分から線形パワーで定義します。発話内の順位相関、SNRを変えた同一区画の追従、実際に残る成分は、問いが異なります。4生成ASR・10種XAIでは指標ごとに順位や符号が変わります。生成ASRはWhisper large-v3、CSJ Transformer（CSJ-T）、CSJ Conformer（CSJ-C）、LaboroTV Conformer（LaboroTV）です。発話内相関は4生成ASR平均でSHAP 0.681、LIME 0.544、正IG 0.523、絶対IG 0.494でした。旧1,000発話の同面積ランダム対照は声と雑音の保持率の差が−0.04 ppです。 [声の優勢度とIG](../../../../../ASR/whisper_ig_reconstruction/notes/research_hub/source-dominance.html) · [10段階SNRと10手法の集計](../../../../../ASR/whisper_ig_reconstruction/notes/research_hub/advisor-xai-tuned.html)
- **本編14〜16ページ｜強い雑音で改善する条件と対照。** 15ページのグラフは白色雑音。確認85発話では同じ−5 dBでも交通雑音で効果が小さく、全保持でCERが改善する条件もあります。棒グラフの「改善量」とAppendixの「処理後−混合音」は符号が反対です。29ページの有効数は白色0 dBのLaboroTVが77件、交通−5 dBのCSJ Conformerが84件、他の表示セルが85件です。31ページの10手法比較では共通有効48件（Grad-CAMは44件）です。旧1,000発話は雑音5群が各200発話で、白色・ピンク・河川は+10 dB、交通・台所は0 dBでした。保持率選定後の追試とは、雑音・SNR・評価器・保持方法を添えて説明します。 [雑音種別の追試](../../../../../ASR/whisper_ig_reconstruction/notes/research_hub/advisor-results.html#cross-asr) · [別ASRの1,000発話比較](../../../../../ASR/whisper_ig_reconstruction/notes/research_hub/cross-asr.html) · [設定選定後の試験](../../../../../ASR/whisper_ig_reconstruction/notes/research_hub/advisor-xai-tuned.html)
- **本編17〜19ページ｜単語の位置が分かることと、実際に切り出せること。** クリーン10発話・29語の数値品質と時間分布を示した後、雑音入り10音声の区間集中度と波形の残存率を見せます。CTCで推定した区間は暫定値として説明し、対象語を含む認識と対象語だけの一致を分けます。次の差分検証では手動確認した境界、区間切り出し対照、聴取を組み合わせます。マスク前のIG同士を引く場合は同じ入力と経路に固定し、トークン数で変わる平均の分母をそろえます。 [クリーン単語IG](../../../../../ASR/whisper_ig_reconstruction/notes/research_hub/clean-word-ig.html) · [単語全体IG](../../../../../ASR/whisper_ig_reconstruction/notes/research_hub/whole-word-ig.html) · [単語別XAI比較](../../../../../ASR/whisper_ig_reconstruction/notes/research_hub/word-xai.html)

## 反映したページ構成

| ページ | 質疑で開くとき | スライドに載せる内容 |
| --- | --- | --- |
| 22 · [研究の手引き](../../../../../ASR/whisper_ig_reconstruction/guide/index.html) · [11月25日以降の実験まとめ](../../../../../ASR/whisper_ig_reconstruction/notes/research_hub/summary-20261125.html)
