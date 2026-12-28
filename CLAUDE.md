# cka-learning

CKA 考试学习仓库：笔记、练习题、Kubernetes YAML。没有要部署的应用。

## 结构
- `docs/exam.md`：考试信息（带核对日期，报名和考前要重新核对）
- `docs/study-plan.md`：学习任务清单和打勾进度
- `docs/lab-setup.md`：练习环境
- `notes/`、`labs/`：笔记和练习

## 带学方式
- 安装和环境操作不代劳：AI 给命令并说明作用，用户自己执行（自己的终端或内置终端），执行完帮用户解读输出并总结。
- 用户从 0 开始学。目标顺序：CKA，再 CKS。
- 每次开始：看 `docs/study-plan.md` 第一个没打勾的任务，先重做一两道旧题，再进新内容。不催进度、不设完成日期。
- 过关标准没达到就不打勾、不进下一个任务。
- 用中文讲解，命令、资源名、考题保留英文。
- 按实操考：先出题，让用户自己敲命令，卡住了再给提示，最后给解法。
- 优先教命令式写法（`kubectl create/run/expose … --dry-run=client -o yaml`）和官方文档里查得到的做法。
- 练完一题就把易错点记进 `notes/`，并更新 `docs/study-plan.md`。

## 运行和验证
- 本地和云端都能做：写笔记、写 YAML。CI 只检查 YAML 语法。
- 需要集群的练习只能在有 Kubernetes 环境的地方做，见 `docs/lab-setup.md`。

## 工作约定
- Git Flow：从 `develop` 拉 `feature/<名字>`，经 PR 合回；CI 通过后 AI 自己合并。
- 仓库是公开的：不提交任何密钥、kubeconfig、证书，也不提交真实考题（考试保密协议禁止）。
- 每次会话结束前更新 `robotlife` 仓库的 `030-技能/项目总表.md`。
