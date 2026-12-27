# NaviLLM

東京の交差点を単語にして、目的地までの道順を作文する小さな Transformer を作りました。

```text
[目的地][出発地] → [次の交差点][次の交差点] …… [目的地]
```

最初の2単語がプロンプトです。緯度経度も、目的地まであと何交差点あるかも教えません。

[![東京駅から新宿駅まで走ってみる](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/isseiyamamoto/NaviLLM/blob/main/demo.ipynb) **東京駅から新宿駅まで走ってみる**

## 結果

デモで東京駅と新宿駅の近くの交差点を選ぶと、最短44手のところを45手で着きました。最初のプロンプトは `[99166][81788]` です。

全域から出発地と目的地を一様に選び、毎回いちばん確率の高い交差点に進みます（Greedy）。1問につき挑戦は1回です。

| 評価 | 完全最短 | 最短の1.1倍以内 | 最短の1.2倍以内 |
| --- | ---: | ---: | ---: |
| 学習終了時の512問 | 88.48% | 未計測 | 98.83% |
| 公開ノートで抽出した512問（seed 42、CPU） | 86.91% | 97.46% | 98.44% |

同じ道路網で、異なる2組の問題を使いました。学習中に見たペアも含み得ます。最短は通過する辺の数で決めています。所要時間や右左折規制などを考慮した実車用のナビには使えません。

## モデル

- 東京周辺の道路グラフを構成する100,550地点を語彙にしました。
- 4層、4ヘッド、隠れ次元256、交差点の埋め込みは64次元。入力と出力で埋め込みを共有します。
- 次の単語は、現在地から直接行ける最大6候補だけで softmax を計算します。
- 重みは9,693,568パラメータ、FP32で約39 MB。推論には別途、道路の接続表が必要です。

## 学習

交差点をひとつ進むと1手（1 hop）。全地点間の最短手数を幅優先探索で計算すると、最大209手でした。1組1バイトで約10.1 GB。これを丸ごとGPUに載せました。

各候補から目的地までの残り手数を $d_i$ として、教師は $p_i = \mathrm{softmax}(-d)_i$ から次の交差点を選びます。温度はずっと1です。たまに寄り道をするので、そこからの帰り方も教材に入ります。学習時にはこの確率分布全体を正解にしています。

```text
1–10 → 11–20 → 21–40 → 41–60 → 61–209 hop → 全域＋復習
```

近所から始め、復習を挟みながら遠くへ行きます。進級ラインは各対象距離帯で到着率50%。長さの異なる経路を詰め合わせ、経路をまたいで attention が働かないようにして、約8,192手ごとに重みを更新しました。

## Google Colabで実行

| ノート | 内容 | Colab |
| --- | --- | --- |
| [demo.ipynb](demo.ipynb) | 出発地と目的地を指定し、生成経路と最短経路を地図で比較 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/isseiyamamoto/NaviLLM/blob/main/demo.ipynb) |
| [evaluate.ipynb](evaluate.ipynb) | 問題数と乱数シードを指定して評価 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/isseiyamamoto/NaviLLM/blob/main/evaluate.ipynb) |
| [train.ipynb](train.ipynb) | 距離表の作成から学習まで | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/isseiyamamoto/NaviLLM/blob/main/train.ipynb) |

デモと評価はCPUでも動きます。手元のJupyter環境では `pip install -r requirements.txt` で依存パッケージを入れてください。

学習には Google Colab の NVIDIA L4 と Google Drive を使います。約4時間で、利用料が発生する場合があります。終了時に保存してランタイムを解放します。今回の実験は789,758更新、累計6,498,550,472手でした。

## 学習済みモデル

[navillm.pt をダウンロード](https://github.com/isseiyamamoto/NaviLLM/releases/download/v1.0.0/navillm.pt) · PyTorch state_dict

SHA-256 `739bf53ffe7b142430d680f0df079493f27396e127d073d891b31a142e03a39e`

デモと評価では重みと [tokyo.npz](tokyo.npz) を自動取得します。ファイル内の `ptr` と `col` が有向グラフの接続表、`ids` が元の地点ID、`lonlat` が経度・緯度です。座標はデモの地点選択と描画に使います。

## License

コードは [MIT License](LICENSE)。道路データ `tokyo.npz` は © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)、[ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) です。
