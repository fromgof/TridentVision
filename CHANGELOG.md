# 更新日志（Changelog）

## 2026-12-27

### 补充权重

- **新增 `assets/tf_image_v3.img`**（11,445,760 B，约 10.9 MiB）：REARCH-v1 基于 **COCO 80 类**训练所得 int8 权重的 TF 卡部署镜像，与仓库文档及演示（person 检测、mAP@0.5 = 0.2066 @96²）为同一模型。
  - 训练来源：`training/runs/s3_qat/last.pt`（COCO train2017 118,287 图，100 epochs int8 QAT，~11.5h）。
  - 镜像布局：LBA 0 超级块（`TRIDENT3` + 区段表 + CRC32）／ LBA 16 权重段 10,187,776 B（加载至 DDR `0x80080000`）／ LBA 20000 ROM 段 1,205,652 B（`rom_blob` + `rom_rle`，加载至 `0x8A200000`）。
  - 完整性：超级块及权重段、ROM 段 CRC32 均校验通过；MD5 `f990474f4666984edb5305eea1a42832`；SHA256 `19b72a628c78fa722d527d4b45e48255a61a84b294f09b3267a94091bf29a33e`。
  - 用法：用 Win32DiskImager 等工具直接刷入 TF 卡即可（见 `docs/tf_card_flash.md`），无需重新训练或导出。
- **`.gitignore` 增加例外** `!assets/tf_image_v3.img`：原 `*.img` 全局忽略规则导致该权重镜像一直未能随仓库发布，本次特列入库。
- **注意**：`assets/` 下 `mem_weights.bin`、`rom_blob.bin`、`rom_rle.bin` 为 2026-08-08 color7c（色块数据集）导出版，与 COCO 版不同。**COCO 80 类权重与配套 ROM 表以本次入库的 `tf_image_v3.img` 为准**（权重段即 COCO 版 mem_weights，ROM 段含配套 rom_blob/rom_rle，可按上表偏移提取）；用 `gen_tf_image_rearch.py` 自行重新生成镜像时请勿混用两套资产。
