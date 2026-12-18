# 让 iPhone 的 Siri 换成 GPT（官方版）

装完约 3 分钟。苹果手机自带的 Siri 会把问题交给千问，这个模块把它换成你自己的大模型（GPT）。

## 开始之前

- 你的 iPhone 需要 **iOS 27.3 或更新**，机型是 **iPhone 15 Pro / 15 Pro Max / 16 系列及更新机型**（iPhone 15、15 Plus 不支持）
- 手机里要已装好 **Surge / Loon / Shadowrocket（小火箭）/ Stash / Quantumult X** 其中任意一个，机场的配置文件也导入好了
- 手机里要有**给你的那串密钥**（安装人会发给你）

---

## 第 1 步 · 导入模块

按你用的工具选一行，点开链接 → 全选复制 → 到对应工具里粘贴。

| 你用的工具 | 怎么导入 |
| --- | --- |
| **小火箭 Shadowrocket** | 配置 → 模块 → 右上角 **「+」** → 粘贴链接 → 打开「Siri 大模型」开关 |
| **Surge** | 模块 → 右上角 **「+」** → 粘贴链接 → 打开「Siri 大模型」开关 |
| **Loon** | 插件 → 添加 → 粘贴链接 → 打开插件 |
| **Stash** | 覆写 → 右上角 **「+」** → 粘贴链接 → 打开该覆写 |
| **Quantumult X** | 「远程重写」里新增一条，粘贴链接内容 |

> ⚠️ 小火箭和 Quantumult X 的人请注意：**不要用"导入配置文件"**，那个入口会替换你现在用的配置文件。
> 要在 **模块**（小火箭）或 **远程重写**（QX）里加。

- 小火箭：https://raw.githubusercontent.com/24488381-hash/siri-llm-cn-gpt/main/official/Shadowrocket/Siri.LLM.shadowrocket.sgmodule
- Surge：https://raw.githubusercontent.com/24488381-hash/siri-llm-cn-gpt/main/official/Surge/Siri.LLM.sgmodule
- Loon：https://raw.githubusercontent.com/24488381-hash/siri-llm-cn-gpt/main/official/Loon/Siri.LLM.lpx
- Stash：https://raw.githubusercontent.com/24488381-hash/siri-llm-cn-gpt/main/official/Stash/Siri.LLM.stoverride
- Quantumult X：https://raw.githubusercontent.com/24488381-hash/siri-llm-cn-gpt/main/official/QuantumultX/Siri.LLM.quanx.conf

## 第 2 步 · 信任证书（iOS 强制流程，3 步）

模块要"看见"Siri 发出的请求，iOS 要求先信任一个本机证书。这只在你自己的手机上做。

1. 在你的代理工具里找到 **HTTPS 解密 / MITM**（小火箭：设置 → HTTPS 解密），点 **生成新的 CA 证书** → **安装证书**
2. iOS 弹出"已下载描述文件"→ 打开 **设置 → 已下载描述文件** → 点右上角 **安装**
3. 回到 **设置 → 通用 → 关于本机**，滑到底 → **证书信任设置** → 找到刚装的那个证书，把开关打开（显示"完全信任"）

> 只信任**你自己刚生成**的证书。别人发给你的证书不要装。

## 第 3 步 · 填密钥

1. 打开手机 **设置 → 千问 → 反馈与申诉** → 浏览器会自动打开一个设置页面
2. 进 **模型** 页 → 粘贴你的 OpenAI API 密钥（在 platform.openai.com 申请）。模型名点旁边的「选择」从列表里挑一个。
3. 点 **保存** → 回 **概览** 页 → 点 **测试连接**

看到回答就说明通了。

## 第 4 步 · 试一句

对 Siri 说：**"问千问，今天北京天气怎么样"** → 回答应该来自 GPT。

面板（就是第 3 步打开的那个网页）里的 **最近请求** 能看到每次提问用的模型和耗时。

---

## 出问题了怎么办

| 现象 | 怎么办 |
| --- | --- |
| 打不开设置页面 | 代理工具没连上；证书没信任（第 2 步做完了吗） |
| 测试连接超时 | 你的分流规则里中转地址没走代理/没走通；确认代理工具已连接 |
| 提示"密钥没填" | 第 3 步的密钥没粘上或粘错位置 |
| 回答还是千问的 | 面板「模型」页里，服务商被改回去了 |
| 联网搜索不生效 | 这套配置需要中转支持 `/v1/responses` 接口，可问安装人 |

## 需要知道的事

- 这个模块会把你的问题发给你的模型服务商（也就是安装人给你配的那家），由它处理
- 它需要在你手机上装一个证书，作用范围仅限这个代理工具
- 苹果以后更新系统可能让这个方法失效，到时安装人会更新
- 有任何问题直接找安装人
