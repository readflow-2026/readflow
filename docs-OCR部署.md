# 纸条扫描 · OCR 云函数部署

前端已经接好：`OCR_ADAPTER` 调用云函数 `ocr`，返回 `{ lines: [{kind:'print'|'hand', text, y, conf}] }`。
你只需要把云函数部署到 CloudBase，并填两个环境变量。

## 一、新建云函数

1. 打开 [CloudBase 控制台](https://console.cloud.tencent.com/tcb)，选环境 `readflow-d3gkc76c9c6f43e03`
2. 左侧「云函数」→「新建云函数」
   - 函数名称：`ocr`（必须正好是这个名字）
   - 运行环境：**Nodejs 18**
   - 创建方式：**上传代码包**
3. 上传本目录打好的 `ocr-function.zip`（含 `index.js`、`merge.js`、`package.json`）
4. 提交后点「保存并安装依赖」，等日志出现安装完成

## 二、填环境变量

函数详情 →「函数配置」→「环境变量」，添加三个：

| 变量名 | 值 |
|---|---|
| `TENCENT_SECRET_ID` | 你的 SecretId（CAM 控制台 → API 密钥管理） |
| `TENCENT_SECRET_KEY` | 你的 SecretKey |
| `DAILY_LIMIT` | `100`（每天最多识别 100 张，防被刷） |

可选：`OCR_REGION` 默认 `ap-shanghai`，和 CloudBase 环境一致即可。

**密钥只放这里，不要写进 index.html，不要提交到仓库。**

## 三、允许前端调用

函数详情 →「权限 / 安全规则」：

- 若显示「仅管理员可调用」，改成 **所有用户可调用**
- 匿名登录也属于「用户」，所以前端不用登录也能用

## 四、测试

1. 打开 https://readflow-2026.github.io/readflow/
2. 笔记页 →「纸条扫描」→ 上传一张书页照片 → 点「识别这一页」
3. 成功时会显示「识别完成：印刷 N 行 · 手写 M 行」，下方两列即可配对
4. 失败会直接提示原因：
   - `缺少 TENCENT_SECRET_ID / TENCENT_SECRET_KEY 环境变量` → 第二步没填
   - `今天的识别额度用完了` → 触发 DAILY_LIMIT
   - 其它 `失败：...` → 看云函数日志

## 五、成本与限额

- 每个接口每月 **1000 次免费**，一页书 2 次（印刷 + 手写），约 500 页/月
- 超了约 0.12 元/次，一页 0.24 元
- 函数内 `DAILY_LIMIT` 是硬闸门：超了直接返回错误，不会继续调接口
- 建议在费用中心设一个 20 元/月预算告警

## 六、代码结构

| 文件 | 作用 |
|---|---|
| `index.js` | 入口：校验图片 → 检查日限额 → 依次调 `GeneralBasicOCR`、`GeneralHandwritingOCR` → 合并返回 |
| `merge.js` | 合并算法：同一位置且文字相同的只留一行；按 `y` 排序 |
| `package.json` | 依赖 `tencentcloud-sdk-nodejs-ocr` |

判定规则（`merge.js`）：

- 两个接口都在同一行给了几乎相同的文字 → 保留印刷那条（手写接口常把印刷体也认出来）
- 只有手写接口给出的行 → 标 `hand`
- 其余 → `print`
- 前端拿到 `hand` 就放在右列等你配对