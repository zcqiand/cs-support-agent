# cs-support-agent — 雲杉科技智慧客服（知之為知之）

[English](README.md) | [简体中文](README.zh-CN.md) | 繁體中文 | [日本語](README.ja.md)

《圖解AI Agent》第 12 章收官專案的實現倉：**Agentic RAG 客服**。
突出點只有一個——**回答自我校驗**：查得到就引原文答，查不到絕不編，轉人工兜底。

```
用户提问 → 意图识别（classify_intent 工具，前台分诊）
  ├─ kb       → 本地检索 TopK 片段 → 片段注入 → 带引用作答（[n]）
  │             → 逐句自我校验（引用存在性 + 片段重叠）
  │             ├─ 过  → citations 事件 + 依据面板
  │             ├─ 败  → 反馈原因重答一次（C038 闭环）→ 再败 → 转人工
  │             └─ 检索空 → 如实说「知识库没有」（不编、不自动转）
  ├─ ticket   → create_ticket 开单留痕 → 人工跟进
  ├─ handoff  → 直接转人工（会话结束，不再自动回）
  ├─ chitchat → 简短寒暄（不查库）
  └─ unknown  → 澄清一次 → 再不明 → 转人工
```

書中 ChromaDB 敘事改為**本地詞頻向量檢索**（純 stdlib，CJK bigram + 餘弦，無網可跑，同等能力教學口徑）；
編排自 v2 起用 **LangGraph StateGraph**（書 ch12 框架對齊：五路由、校驗重答條件邊、轉人工收口全部入圖）。

## 快速開始

```bash
# 后端（无 Key、无网全绿）
pip install -e ".[dev]"
pytest -q                                    # 110 项测试

# 离线演示（LLM_MODE=mock，分流标记词驱动，无需任何 Key）
python -m cs_support_agent                   # 127.0.0.1:8803

# 前端
cd frontend
npm install --registry=https://registry.npmmirror.com
npm run dev                                  # 127.0.0.1:5803（/api 代理 → 8803）

# live 模式：复制 .env.example 为 .env，填 OpenAI 兼容三件套（LLM_MODE=live）
```

mock 模式演示話術：`商品怎么退货？`（引用作答）· `年终奖什么时候发？`（檢索無結果）
· `我们部门的打印机坏了，帮我登记报修工单`（開單）· `嗯嗯就那个事儿`×2（澄清→轉人工）· `转人工`。

## 三分支兜底（書第 12 章護欄，全部真實實現 + live 冒煙實測）

| 分支 | 觸發 | 行為 | live 實測（MiniMax-M3） |
|---|---|---|---|
| 檢索無結果 | 檢索最高分 < 0.12 | 固定文案如實說 + 詢問轉人工，不調 LLM 不編造 | 「年終獎」→ 如實告知無資料 ✓ |
| 意圖不明 | unknown 澄清一次仍不明 | 固定文案 + 自動轉人工 | 澄清→再問→ended ✓ |
| 校驗不過 | 句無引用 / 越界引用 / 片段重疊 < 0.3 | 反饋原因重答一次 → 再敗轉人工；答案絕不帶病上線 | 真模型同義改寫被攔 → 喂回重答 ✓ |
| 意圖=轉人工 | classify_intent = handoff | 不再起生成輪，直接收尾 | 轉人工後訊息被攔截 ✓ |

**引用鐵紀律**：答案的 [n] 必須指向本次檢索返回的片段；每個實質句與所引片段的
bigram 詞重疊 ≥ 0.3。寧可答「不知道，轉人工」，不許編。live 實測答案樣例：

> 商品簽收後 7 天內可申請退貨 [1]，且商品需保持原包裝且配件齊全 [1]。
> 關於運費，非質量問題退貨的運費由買家承擔 [1]。

## 結構

```text
src/cs_support_agent/
├── config.py        # env 装配，fail-fast（LLM_MODE 必填，live 三件套缺一拒启）
├── llm.py           # LLMClient 协议 + LiveLLM（<think> 剥离 / wire 回传）+ FakeLLM 测试件
├── mock_llm.py      # MockLLM 离线演示件（分流标记词）
├── store.py         # SQLite thin DAO（sessions/messages/kb_articles/tickets）
├── kb.py            # ★ 检索器：CJK bigram 词频向量 + 余弦 TopK + 命中阈值
├── kb_seed.py       # 16 条虚构 FAQ（售后/账号/报销/通用；刻意不覆盖薪酬=无结果演示位）
├── verify.py        # ★ 引用校验器：句级引用存在性 + 片段重叠；失败拒绝
├── agent/
│   ├── prompts.py   # 人设「杉杉」+ 引用纪律 + 片段注入 + 固定兜底文案
│   ├── tools.py     # classify_intent / answer_with_citations / create_ticket / handoff_to_human
│   ├── graph.py     # ★ 客服流程图：五路由+校验重答条件边+转人工入图（12 节点 StateGraph）
│   └── support.py   # 客服 Agent 接线层（SSE 队列旁路，图跑 daemon 线程）
└── api/routes.py    # REST + SSE（M05 前端唯一消费面）
frontend/            # React 18 + TS：对话页（引用面板）/ 知识库页 / 工单页
```

## 護欄清單

- 轉人工後會話 `handed_off`，後續訊息走 error 事件攔截，不再自動回覆；
- 會話輪次上限 20（觸頂不調 LLM 直接轉人工收尾）；單輪工具迴圈 ≤4；
- 檢索/LLM 異常一律轉 `error` 事件，會話不崩；
- KB 輪答案流式緩衝，校驗透過才發出（思維鏈 reasoning 可直髮，答案不行）；
- 知識庫 16 條全部虛構（雲杉科技/政策數字/400 號碼），檔案頭註明示意。

## 驗收

```bash
pytest -q                        # 110 passed，无 Key 无网
python -m cs_support_agent       # mock 离线可演示（8803）
cd frontend && npm run build     # tsc + vite 构建通过
```

功能全景見 [docs/functions/function-tree.md](docs/functions/function-tree.md)（6 模組全部已上線）。

## 配套書籍及章節對映

> 同一案例倉後續接入其他書籍時，在此節下新增書籍小節。

### 書一《圖解AI Agent：從零開始開發多場景應用》（卷四）

- 書稿定位：xr-know-015，第 12 章正文程式碼塊掛本倉 `source=` 錨點
- 配套版本：`v2.0.0-20261006`（registry 凍結 tag，程式碼以此為準）

| 章 | 章題 | 對應原始檔 |
| :--- | :--- | :--- |
| 12 | 智慧客服 | `frontend/src/api.ts` + `frontend/src/pages/Chat.tsx` + `frontend/src/pages/Knowledge.tsx` + `frontend/src/pages/Tickets.tsx` + `src/cs_support_agent/agent/graph.py` + `src/cs_support_agent/agent/prompts.py` + `src/cs_support_agent/agent/support.py` + `src/cs_support_agent/agent/tools.py` + `src/cs_support_agent/api/routes.py` + `src/cs_support_agent/config.py` + `src/cs_support_agent/kb.py` + `src/cs_support_agent/kb_seed.py` + `src/cs_support_agent/llm.py` + `src/cs_support_agent/main.py` + `src/cs_support_agent/mock_llm.py` + `src/cs_support_agent/store.py` + `src/cs_support_agent/verify.py` |

