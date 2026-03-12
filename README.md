# koten-column

`Kotomiya07/kuzushiji-dataset-yolo` を使って、日本古典籍画像から以下を検出する YOLO 学習スクリプトです。

- `chars`: 文字領域 4,338 クラス
- `columns`: 列領域 1 クラス
- `segments`: セグメント領域 1 クラス

データセットは parquet 内に画像バイト列と YOLO 正規化 bbox を持っており、このプロジェクトではそれを Ultralytics YOLO が読めるディレクトリ構造に展開してから学習します。split は `book_id` 単位の holdout-test で、同一書誌が train/val/test にまたがらないようにしています。デフォルト比率は `train/val/test = 0.8/0.1/0.1` です。

## Setup

```bash
uv sync --python 3.12
```

## Prepare data

初回実行時に `Kotomiya07/kuzushiji-dataset-yolo` を自動で取得します。

```bash
uv run koten-prepare-yolo --task columns
uv run koten-prepare-yolo --task segments
uv run koten-prepare-yolo --task chars
```

出力先:

- `artifacts/yolo/<task>/train0.800_val0.100_test0.100_rev<dataset_sha12>/images/{train,val,test}`
- `artifacts/yolo/<task>/train0.800_val0.100_test0.100_rev<dataset_sha12>/labels/{train,val,test}`
- `artifacts/yolo/<task>/train0.800_val0.100_test0.100_rev<dataset_sha12>/dataset.yaml`
- `artifacts/yolo/<task>/train0.800_val0.100_test0.100_rev<dataset_sha12>/manifest.json`
- `artifacts/yolo/<task>/train0.800_val0.100_test0.100_rev<dataset_sha12>/book_splits.csv`

同じ task・同じ split 設定・同じ Hugging Face dataset revision なら同じ prepared dataset を再利用し、別の実験名で学習しても画像とラベルを複製しません。元データセットの revision が変わった場合は別キャッシュに切り替わります。

小さく確認したい場合:

```bash
uv run koten-prepare-yolo --task columns --limit 10 --output-dir artifacts/smoke
```

## Train

列やセグメントのようなレイアウト検出から回すなら `yolo11n.pt` で十分に高速です。

```bash
uv run koten-train-yolo --task columns --model yolo11n.pt --epochs 100 --imgsz 1280
uv run koten-train-yolo --task segments --model yolo11n.pt --epochs 100 --imgsz 1280
uv run koten-train-yolo --task chars --model yolo11n.pt --epochs 100 --imgsz 1280
```

学習結果はデフォルトで `experiments/` に保存され、各実験ディレクトリには `book_splits.csv` が自動出力されます。

文字検出はクラス数が多いので、まずは以下のように小さく回して GPU メモリ量を確認するのが安全です。

```bash
uv run koten-train-yolo --task chars --model yolo11n.pt --epochs 10 --batch 4 --imgsz 960
```
