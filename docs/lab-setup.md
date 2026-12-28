# 练习环境

| 方式 | 适合 | 说明 |
|---|---|---|
| 浏览器里的现成环境（如 killercoda.com） | 马上开始、零安装 | 时间有限，不保存状态 |
| 本机 kind | 日常练 kubectl、工作负载、网络 | 需要 Docker 兼容的运行时 |
| 本机或云上的 2–3 台 Linux 虚拟机 + kubeadm | 安装、升级、节点排错（kubeadm 和节点排错必需） | 最接近考试环境 |

## 建议
- 阶段 0–1：本机装 Docker 兼容运行时（如 colima）+ kubectl + kind。
- 第 21 周起和整个 CKS：用 3 台 Linux 虚拟机（如 Lima，每台 2 CPU / 4 GB）跑 kubeadm。

本机情况（2026-12-28）：x86_64 Mac，32 GB 内存，尚未安装 docker、kubectl、kind、helm。
