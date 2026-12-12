# CircuitNet-ISPD15_benchmarks-part8（CircuitNet-ISPD15 子集，第 8／38 個）

這個 repo 放：routability 特徵與壅塞圖（`routability_features.tar.gz` 的 part067～part076）。

CircuitNet-ISPD15 子集分成 38 個 repo，每個約 0.5 GB，給有大小限制的鏡像工具下載。要用某個檔案，放它的 repo 都要下載，對照表在下面。總索引在 [eda-benchmarks](https://github.com/chihyu-wang-tsmc/eda-benchmarks)。

## 來源

CircuitNet 官方 [Google Drive 資料夾](https://drive.google.com/drive/folders/1GjW-1LBx1563bg3pHQGvhcEyK2A9sYUB)裡的 `CircuitNet-ISPD15/` 子資料夾，和 `CircuitNet-N28/`、`CircuitNet-N14/` 並列；官網的下載頁沒有列出這個子資料夾。程式碼和說明在 [circuitnet/CircuitNet](https://github.com/circuitnet/CircuitNet) 和[官網](https://circuitnet.github.io/)。2026-12-12 下載，從子資料夾的 5 個檔案（23,789,594,557 bytes）收錄 3 個、19,109,476,876 bytes，內容沒有修改。Google Drive 不提供雜湊值，所以每個檔案都核對了位元組數，並用 gzip 和 tar 從頭讀到尾確認完整；`SHA256SUMS` 是下載時算的。

授權：BSD-3-Clause。`LICENSE` 是 Google Drive 上層資料夾授權檔的原文。

CircuitNet 是 IEEE TCAD 2023 論文 [CircuitNet: An Open-Source Dataset for Machine Learning in VLSI CAD Applications with Improved Domain-Specific Evaluation Metric and Learning Strategies](https://ieeexplore.ieee.org/document/10158384) 的資料集。CircuitNet-ISPD15 以 [ISPD 2015 比賽](https://www.ispd.cc/contests/15/ispd2015contest.html)的設計為基礎，用商用 EDA 工具跑出多組佈局；官網說這個版本只支援壅塞預測。

## 收錄範圍

| 檔案（`CircuitNet-ISPD15/` 底下） | 內容 | 大小（bytes） | 放在 |
|---|---|---|---|
| `LICENSE`（上層資料夾） | BSD-3-Clause 原文 | 1,505 | 每個 repo |
| `graph_features/graph_infromation.tar.gz` | 16 個設計的 graph 屬性（node、net、pin 三種 `.npy`）。檔名的 infromation 是官方原本的拼法 | 123,753,781 | part1 |
| `routability_features.tar.gz` | 14 個設計、533 個樣本。特徵：cell_density、macro_map、5 種 RUDY（RUDY、RUDY_long、RUDY_short、RUDY_pin、RUDY_pin_long）、水平／垂直 net_density。壅塞圖：early global routing 和 global routing 各有 overflow 和 utilization 兩種，各分水平、垂直 | 7,588,018,472 | part1～part16 |
| `DEF.tar.gz` | 每個樣本一個 DEF，共 533 個（`DEF/<樣本>.def.gz`，DEF 本身也用 gzip 壓過） | 11,397,704,623 | part16～part38 |

每個樣本一個檔，檔名是樣本編號、設計和 utilization 參數（0.7～0.9），例如 `1-mgc_pci_bridge32_b-util_0.9`。各設計的樣本數：mgc_des_perf_a 45、mgc_edit_dist_a 45、mgc_fft_a 45、mgc_fft_b 43、mgc_matrix_mult_a 45、mgc_matrix_mult_b 44、mgc_matrix_mult_c 44、mgc_pci_bridge32_a 27、mgc_pci_bridge32_b 45、mgc_superblue11_a 30、mgc_superblue12 30、mgc_superblue14 30、mgc_superblue16_a 30、mgc_superblue19 30。DEF 和 routability 的樣本名稱一一對應。

DEF 的 COMPONENTS 有每個 cell 的擺放座標，NETS 有連線；抽查的 DEF 裡大部分 net 已經帶繞線（ROUTED），所以不是純 place 階段的 DEF。這個資料夾沒有 LEF；ISPD 2015 比賽原始的 `cells.lef`、`tech.lef` 在 [ISPD2015_benchmarks](https://github.com/chihyu-wang-tsmc/ISPD2015_benchmarks)，抽查過 DEF 用到的 cell 類型都在裡面。

超過 49 MiB 的檔案切成 49 MiB 的分割檔（`檔名.part00`、`.part01`……）；routability_features 和 DEF 的分割檔超過 100 個，編號用三位數（`.part000`、`.part001`……）。每個 repo 另外都有：

- `LICENSE`：BSD-3-Clause 原文。
- `MANIFEST.tsv`：Google Drive 上 `CircuitNet-ISPD15/` 全部 5 個檔案和上層 `LICENSE` 的路徑、大小、SHA-256、核對方式、存放位置和 Drive 檔案 ID。沒收錄的標 `not-downloaded`；要補抓時可用 `https://drive.usercontent.google.com/download?id=<drive_id>&export=download&confirm=t`。`stored_as` 的 `part2:007-016` 表示 part2 放 `part007`–`part016`。
- `SHA256SUMS`：合併後各檔案的 SHA-256。

## 沒有收錄

`graph_features/instance_placement_gcell.tar.gz`（1,955,989,756 bytes）、`graph_features/instance_placement_micron.tar.gz`（2,724,127,925 bytes），共約 4.68 GB：每個樣本的 instance 擺放位置。DEF 的 COMPONENTS 已經有擺放座標，所以沒收；都列在 `MANIFEST.tsv`。

## 各 repo 內容

| Repo | 內容 | 大小 |
|---|---|---|
| [part1](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part1) | `graph_infromation.tar.gz` part00～part02、`routability_features.tar.gz` part000～part006 | 483.4 MB |
| [part2](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part2) | `routability_features.tar.gz` part007～part016 | 513.8 MB |
| [part3](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part3) | `routability_features.tar.gz` part017～part026 | 513.8 MB |
| [part4](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part4) | `routability_features.tar.gz` part027～part036 | 513.8 MB |
| [part5](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part5) | `routability_features.tar.gz` part037～part046 | 513.8 MB |
| [part6](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part6) | `routability_features.tar.gz` part047～part056 | 513.8 MB |
| [part7](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part7) | `routability_features.tar.gz` part057～part066 | 513.8 MB |
| [part8](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part8) | `routability_features.tar.gz` part067～part076 | 513.8 MB |
| [part9](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part9) | `routability_features.tar.gz` part077～part086 | 513.8 MB |
| [part10](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part10) | `routability_features.tar.gz` part087～part096 | 513.8 MB |
| [part11](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part11) | `routability_features.tar.gz` part097～part106 | 513.8 MB |
| [part12](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part12) | `routability_features.tar.gz` part107～part116 | 513.8 MB |
| [part13](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part13) | `routability_features.tar.gz` part117～part126 | 513.8 MB |
| [part14](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part14) | `routability_features.tar.gz` part127～part136 | 513.8 MB |
| [part15](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part15) | `routability_features.tar.gz` part137～part146 | 513.8 MB |
| [part16](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part16) | `routability_features.tar.gz` part147、`DEF.tar.gz` part000～part008 | 497.5 MB |
| [part17](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part17) | `DEF.tar.gz` part009～part018 | 513.8 MB |
| [part18](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part18) | `DEF.tar.gz` part019～part028 | 513.8 MB |
| [part19](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part19) | `DEF.tar.gz` part029～part038 | 513.8 MB |
| [part20](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part20) | `DEF.tar.gz` part039～part048 | 513.8 MB |
| [part21](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part21) | `DEF.tar.gz` part049～part058 | 513.8 MB |
| [part22](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part22) | `DEF.tar.gz` part059～part068 | 513.8 MB |
| [part23](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part23) | `DEF.tar.gz` part069～part078 | 513.8 MB |
| [part24](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part24) | `DEF.tar.gz` part079～part088 | 513.8 MB |
| [part25](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part25) | `DEF.tar.gz` part089～part098 | 513.8 MB |
| [part26](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part26) | `DEF.tar.gz` part099～part108 | 513.8 MB |
| [part27](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part27) | `DEF.tar.gz` part109～part118 | 513.8 MB |
| [part28](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part28) | `DEF.tar.gz` part119～part128 | 513.8 MB |
| [part29](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part29) | `DEF.tar.gz` part129～part138 | 513.8 MB |
| [part30](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part30) | `DEF.tar.gz` part139～part148 | 513.8 MB |
| [part31](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part31) | `DEF.tar.gz` part149～part158 | 513.8 MB |
| [part32](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part32) | `DEF.tar.gz` part159～part168 | 513.8 MB |
| [part33](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part33) | `DEF.tar.gz` part169～part178 | 513.8 MB |
| [part34](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part34) | `DEF.tar.gz` part179～part188 | 513.8 MB |
| [part35](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part35) | `DEF.tar.gz` part189～part198 | 513.8 MB |
| [part36](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part36) | `DEF.tar.gz` part199～part208 | 513.8 MB |
| [part37](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part37) | `DEF.tar.gz` part209～part218 | 513.8 MB |
| [part38](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part38) | `DEF.tar.gz` part219～part221 | 145.4 MB |

## 還原

全部 38 個都下載後，疊到同一個資料夾再合併分割檔：

```bash
for i in $(seq 1 38); do git clone --depth 1 https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part$i.git; done
mkdir -p ISPD15
for i in $(seq 1 38); do cp -r CircuitNet-ISPD15_benchmarks-part$i/CircuitNet-ISPD15 ISPD15/; done
cp CircuitNet-ISPD15_benchmarks-part1/{LICENSE,MANIFEST.tsv,SHA256SUMS} ISPD15/
cd ISPD15
for p in $(find CircuitNet-ISPD15 -name '*.part00' -o -name '*.part000'); do f=${p%.part*}; cat "$f".part* > "$f" && rm "$f".part*; done
sha256sum -c SHA256SUMS
```

三個壓縮檔都是一般的 `.tar.gz`，用 `tar -xzf` 解開。routability 解開後約 48 GB，先確認空間。
