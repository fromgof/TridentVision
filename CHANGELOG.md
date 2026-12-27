# 更新日志（Changelog）

## 2026-12-27

### 补充权重

- **新增 `assets/tf_image_v3.img`**（11,445,760 B，约 10.9 MiB）：REARCH-v1 基于 **COCO 80 类**训练所得 int8 权重的 TF 卡部署镜像，与仓库文档及演示（person 检测、mAP@0.5 = 0.2066 @96²）为同一模型。
  - 训练来源：`training/runs/s3_qat/last.pt`（COCO train2017 118,287 图，100 epochs int8 QAT，~11.5h）。
  - 镜像布局：LBA 0 超级块（`TRIDENT3` + 区段表 + CRC32）／ LBA 16 权重段 10,187,776 B（加载至 DDR `0x80080000`）／ LBA 20000 ROM 段 1,205,652 B（`rom_blob` + `rom_rle`，加载至 `0x8A200000`）。
  - 完整性：超级块及权重段、ROM 段 CRC32 均校验通过；MD5 `f990474f4666984edb5305eea1a42832`；SHA256 `19b72a628c78fa722d527d4b45e48255a61a84b294f09b3267a94091bf29a33e`。
  - 用法：用 Win32DiskImager 等工具直接刷入 TF 卡即可（见 `docs/tf_card_flash.md`），无需重新训练或导出。
- **`.gitignore` 增加例外** `!assets/tf_image_v3.img`：原 `*.img` 全局忽略规则导致该权重镜像一直未能随仓库发布，本次特列入库。
- **注意**：`assets/` 下 `mem_weights.bin`、`rom_blob.bin`、`rom_rle.bin` 原为 2026-08-08 color7c（色块数据集）导出版，与 COCO 版不同；已于本次提交同步替换为 COCO 版（见下节），旧版以 `*_color7c.bin` 改名保留。

### assets 三件套同步为 COCO 版

- 从 `tf_image_v3.img` 提取 COCO 版资产并替换：`mem_weights.bin`（权重段，magic `0x00FBCFEE`）、`rom_blob.bin`（ROM 段偏移 0 起 884,736 B）、`rom_rle.bin`（ROM 段偏移 `0x100000` 起 157,076 B，首字 = 85/NJOBS 校验通过）。
- 旧 color7c 版改名保留：`mem_weights_color7c.bin`、`rom_blob_color7c.bin`、`rom_rle_color7c.bin`（不删除，供色块实验复现）。
- 替换后 `assets/` 三件套与 `tf_image_v3.img` 内对应段**逐字节一致**，用 `gen_tf_image_rearch.py` 重新生成的镜像与入库镜像等效，不会再出现"重新生成变成色块模型"的错配。
- COCO 版 MD5：`mem_weights.bin` = `f82695e0e8ee596d190e537e1030239c`；`rom_blob.bin` = `53e471fa859d41fb8ae8fd49cb6f0138`；`rom_rle.bin` = `8dec28c40f240771f3cc6dcba0fa276a`。
- 注意 `mem_input.bin` 未改动（测试输入帧，与模型权重无关）。
