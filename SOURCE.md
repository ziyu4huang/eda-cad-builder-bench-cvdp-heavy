# CVDP heavy context — git bundles

外部 repo `eda-cad-builder-bench-cvdp-heavy`,以 git submodule 掛在
`eda-cad-builder` 的 `vendor/external/cvdp-heavy/`。

## 來源

- 上游:NVIDIA CVDP benchmark dataset,`https://huggingface.co/datasets/nvidia/cvdp-benchmark-dataset`
- 版本 v1.1.0;目錄 `cvdp_v1.1.0_agentic_heavy_code_generation_public/`(上游的目錄名、檔名、`README.md`、
  `manifest.txt` 原樣保留);抓取日 2026-12-20。
- 每個 bundle = 一個 heavy 題目 context repo 的上游 sanitize 版(git bundle,`git clone <file> <dir>` 可還原)。
- 本 repo 的 `MANIFEST.sha256` = `tools/agentbench/cvdp_agentic_pins.json` 的 `heavy_bundles[*].sha256`,
  逐檔核對一致後才 commit。

## 收錄範圍

上游共 40 個 bundle;這裡收 35 個 = no_commercial heavy 分集 75 題所引用的 36 個 repo,
扣除 SoomRV(1,034,308,434 bytes;單檔超過 1 GB,不收 → 1 題不收)。
未被該分集引用的 4 個 bundle(ULX3S_FPGA_Sobel_Edge_Detection_OV7670、caliptra-rtl、pequeno_riscv、
vortexgpu)不收。合計 296.9 MB。

## 分片(超過 GitHub 單檔 100 MB 上限)

`learn_fpga`(114,252,748 bytes)照 sky130 repo 的先例切成 `cvdp_agentic_heavy_learn_fpga.bundle.part-00`
與 `.part-01`(64 MiB + 其餘),**不用 Git LFS**(LFS 客戶端要另行安裝、物件要連網拉,破壞離線搬入契約)。
還原:`cat cvdp_agentic_heavy_learn_fpga.bundle.part-* > cvdp_agentic_heavy_learn_fpga.bundle`
(sha256 = 表中 learn_fpga 那一列;`tools/make_cvdp_agentic_taskpack.sh` 自動串接,使用者不必手動做)。

## 授權

- CVDP dataset:非代碼(題目文字 / context)= CC BY 4.0;代碼 = Apache-2.0。
- 每個 bundle 內是該題目原始開源 repo 的快照,**各自的授權在 bundle 內的 LICENSE 檔**;
  再散布與使用時以該 repo 的授權為準。

## 明細

| repo | bytes | sha256 |
|---|---:|---|
| 2dconv-FPGA | 15961825 | 3334c18095e6e9bfc2055b623c504bba271ec7a8a8bbc683b760f4163a59b79d |
| 802.11a | 2333570 | a26ac271d966bbd1f9f1aba96e37de9787fa0053e8c98a59f250f2149c69d31b |
| I2SRV64 | 5170349 | 4c29e846c28203a6e595b8b43bfeacba4bf458ba3daf439fc542d63e70b60d43 |
| NoobsCpu-8bit | 13407788 | 56e05dc3fb07ccac09cefb15b16d060eb0ea760472b76c555de7ff5102fc34ef |
| RISC-V | 6618935 | 234664613476c3d65b268b9f60d2ab3c0fd384caa2f297c18a31ab7002b89c3a |
| ULX3S_FPGA_Camera_Streaming | 137851 | 91cebc6767b128e4fee6a40a48f049f328fb733533caffa7bde874bb16b2df95 |
| async-fifo | 1035758 | cdca16b076dba57a23d0bad06ddedcb6578234d3669d7068e7f33996187cc132 |
| axi4_lite | 220180 | a55aa65c6bc9c1e7e45d4e474d740027dc694537e49d06819c6edac1ff253dc3 |
| axis | 15883 | 134898deb752820508c4788fce69553f722702239125eb74362506e8d0a9b2a1 |
| corundum | 2935390 | 1951c80caa17f499d487c075c4fe7c4d6d4b8841bb2e948d9ba08408943d4e49 |
| cv32e40p_1 | 1806704 | f9d7c29a6b303d17e3ad16d1b478d2d4140bdf34e9ae8d745af3a5dddfabfc4f |
| cva6_riscv_core | 40075996 | 1c0aeb5e9edb322f65229d689939c7a64fa4cbe61d997d726430bd691bb2c6c5 |
| ddr4_controller | 1308888 | a2dbc9827cdffda91ad9eb5ca0dce6bdfe2c98ebc912d7ee6548de193ec8d1dd |
| deepfreeze | 23222946 | d0a5d5e46a33b5fbba5024044a30323beb812332a8d11bec441deee7cfef6dd9 |
| detect_human_faces | 5820569 | 22723d5400300f74ce03ef0a42a222758045c548dbf087c0bf2e27b68173c7ad |
| dual_core | 2537447 | f282352f15a2101cdd8c01bb5e97b5d4216a5e69f3a69c7686313de153450ef5 |
| edma | 31809 | 9202f04bb5996a06325d5a4a034c466bfeea3968a1fa26fe01c9344516b490a4 |
| enso | 335068 | 2fdc7de30c4f7da59591d51ee26ff7127387f9065db4c967e352ea6285cc0bf1 |
| ext_cheriot-ibex | 2412529 | 42dec742704825e14b68bbe9a0e461cca9ed001cb88a8d00ec2f113ce48701aa |
| fabulous_fabric | 504021 | 73a5780be90441176d5eaf76f602f6f45b5480fa2dd5c5fb74162f9deb38fe55 |
| fpga_nes | 1302283 | 3119b8c47aa22ac6eb5714a4e869d014e8f85173cc746570d4d9029cc77d0de7 |
| fpu_wrappers | 463837 | 683159640ff464469ae3d2342c256ced7dd8f14edb0f5335e6cc9e7736ce8693 |
| friscv | 888766 | c0a690c0c93c22c47bb260421f200924f8ba59f99bfe78f4c11cf4c6f1eea6e7 |
| i2c | 86965 | 73dfcdabf2c484b3565daf8f2152d281fad8881152cf224cd5866a3c66c4cd61 |
| learn_fpga | 114252748 | e59d3a2c88b1b3fb1a3e79e5c5b94c2bd2578a83ce4c4fe279256599156d9cee |
| opene902 | 26817375 | 48017b2b1195420cbeff34e909664f5352370cc4f8954a8e880dc41336fe46a6 |
| polyphony | 22574536 | add1dc2bcb03835b6d6529421864f67f58ee035937aa9d4cd1ef6d66db81035b |
| pulpino | 112983 | c42c3bb085d6f21b72e47ff910a38915ab8fa44bf1bbf990212cf026bc29f505 |
| rvx | 544966 | e07e08d6273faf276a2c4bc120b084a5289d9b1c82ff567b49d3dc63ec0e8d49 |
| schoolMIPS | 9848 | 6678ed1708d5b19954014f876091f5015b5d30c395976825792e41c07e9a76cb |
| usb_cdc | 2774406 | 984bbe04d15cc337ac77c5b8a3f3381cf443cd053a233213aa287b74b6e7a04a |
| verilog_axi | 169877 | 76dbd89bbbb7cdc62c904f4ee397bd6c2e2f7a07fe28f9349628f13c8d9e04b3 |
| verilog_ethernet | 314867 | 640a387df05b97dbab3a3c5907118d9c6ddb9f825c02b18206f10087b4ed7695 |
| verilog_pcie | 577226 | 9cc2d27756b8bb20d93d76a9cba117532801956a57172cdf8ff592f335010d8f |
| wifi_ldpc_codec | 163843 | cb0d984910f42633b15334a4f2c37540da8d38e84fa8c4dcbf6e7ad301f9aa5d |
