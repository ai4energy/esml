# ESML — 能源系统建模语言

面向能源系统的声明式建模语言（**ESML v2.0** 冻结规范）：模型编译为扁平方程系统，经结构分析、指标约简与多核稀疏求解（自适应并行雅可比、BLT 层级并行、图分解 Schur 补、刚性 `BDF(1..5)`、`Events-R5`）完成稳态、动态、优化与控制计算。本仓是 ESML 引擎的**公开主页**：免费社区版/学术版二进制、快速上手、授权说明与反馈入口。语言规范在 [`ai4energy/esml-language`](https://github.com/ai4energy/esml-language)，开源标准库 **`ESL v2.0`** 在 [`ai4energy/esml-libraries`](https://github.com/ai4energy/esml-libraries)。

## 安装与三级授权上限

从 [最新发布](https://github.com/ai4energy/esml/releases) 下载公开版：

```bash
tar -xzf esml-*-linux-x86_64.tar.gz
export PATH="$PWD/esml-linux-x86_64:$PATH"
esml --version
```

包内包含引擎、物性后端（`libesml_mmprops_ffi.so`）与开源标准模型库 **`ESL v2.0`**（`00-core/`..`10-multi-energy/`）。

- **免费公开社区版（免申请）**：展平未知量 **`≤ 512`**（非商业，覆盖课程、单元设备与教学算例）；
- **高校实名学术版（`.edu.cn` 实名年签 `.lic`）**：展平未知量 **`≤ 4,096`**（覆盖研究生课题与科研复现）；
- **鼎拓商业版（深圳鼎拓智控科技有限公司授权）**：**无规模上限**（20 万+ 未知数多核 `--threads` 并行、常驻 DTIL 会话、`.esmlx`、`ESML Pro` 1,084 件工业库与 `MMProps R6` 专精物性）。

```bash
esml solve 01-power-grid/benchmarks/ieee14.esml -L . --json
```

## 结果里有什么

`--json` 返回一份可直接消费的结果契约，而不只是数值：

```json
{
  "apiVersion": "esml.solve/v1",
  "values": [
    { "path": "tclab.T1", "value": 339.007, "unit": "K" }
  ],
  "meta": {
    "engineVersion": "1.9.0",
    "docHash": "612e8b85…",
    "durationMs": 0.423,
    "converged": true,
    "iterations": 2,
    "residual": 1.73e-16,
    "residualTolerance": 3.40e-08,
    "unitCoverage": { "known": 2, "total": 2, "complete": true }
  }
}
```

- `unit`：一致 SI 单位下的量纲表达式；模型未声明单位时为 `null`，引擎不猜。
- `docHash`：源文件 SHA-256，可作缓存/归档键。
- `converged`：成功信封恒为 `true`；未收敛非零退出，不返回半个结果。
- `iterations` / `residual` / `residualTolerance`：求解质量，残差与门限可直接比较。
- `unitCoverage`：有多少变量真正带了单位，一眼判断结果能否直接进后处理。
- 失败时 stderr 末行是 `esml.error/v1`（稳定 `code` + `hint`）；Python/Julia
  客户端抛 `EsmlError` 并带 `.code`。

完整字段、失败语义与客户端映射见
[结果契约](https://docs.ai4energy.cn/esml/results)。

## Python 与 Julia

两个客户端均为 **MIT**，通过公开的 `esml.*/v1` JSON 协议调用引擎，不含引擎代码。
公开面是**一次性调用**（每次一个进程，不保留状态）：

```bash
pip install git+https://github.com/ai4energy/esml-python
```

```julia
using Pkg
Pkg.add(url = "https://github.com/ai4energy/esml-julia")
```

```python
from esml import simulate, solve

print(solve("quickstart/decay.esml", system="S").values)
traj = simulate("quickstart/decay.esml", (0.0, 1.0), 20,
                observe=["m.x"], system="S")
print(traj.series["m.x"][-1])
```

```julia
using ESML

println(solve("quickstart/decay.esml"; system = "S").values)
traj = simulate("quickstart/decay.esml", (0.0, 1.0), 20;
                observe = ["m.x"], system = "S")
println(traj.series["m.x"][end])
```

## 教程与文档

- [十分钟跑通 IEEE 300 潮流](tutorials/ieee300/README.md)：命令行 / Python / Julia 三份实测脚本。
- [常见问题](FAQ.md)：学术版/商业版、规模上限、DTIL、商业许可。
- [排错](TROUBLESHOOTING.md)：找不到二进制、超限、物性后端、单位警告。
- 烟测：`sh scripts/smoke.sh "$ESML_HOME"`（版本 / solve / simulate / DTIL 门 / 规模门）。

## 版本

| 版本 | 展平未知量 | 能力 |
| --- | --- | --- |
| **学术版**（公开下载） | ≤ 16,384 | 引擎核心（`solve` / `simulate` / `import` / `check`），学术/教学/个人非商业用途免费 |
| **商业版** | 无限制 | 完整能力，含常驻数字孪生（DTIL）会话；商业用途需授权 |

学术版覆盖课程与中小规模模型（例如 IEEE 300 节点：4,604 未知量）。超限模型在求解前
**响亮报错**，报实际规模、上限与联系方式，绝不静默降阶。

## 许可

- **Python 客户端** [`esml-python`](https://github.com/ai4energy/esml-python)：MIT。
- **Julia 客户端** [`ESML.jl`](https://github.com/ai4energy/ESML.jl)：MIT。
- **ESML 引擎**（本仓分发的二进制）：**商业软件，不是 MIT**。学术版非商业用途免费；
  商业用途需取得商业许可 —— **mingtao.li@gmail.com**。

完整条款见 [`LICENSE.md`](LICENSE.md)。

## 反馈

我们想知道你在建什么模型、卡在哪一步：

- [提交反馈 issue](https://github.com/ai4energy/esml/issues/new?template=feedback.md)
- [Discussions](https://github.com/ai4energy/esml/discussions) 提问与交流
- 邮件 **mingtao.li@gmail.com**

安装、第一个模型、第一条报错这类「第一英里」问题按 bug 处理。

## 状态

首发目标平台为 Linux x86_64。Windows / macOS 构建与物性内核的 Python / Julia
薄壳在路线图上；MIT 客户端在对应平台的 `esml` 二进制出现后即可使用。
