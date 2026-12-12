# cs-support-agent — スプルーステック・スマートカスタマーサポート（知っていることを答える）

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | 日本語

書籍『図解AIエージェント：ゼロから始めるマルチシナリオアプリケーション開発』第 12 章の総仕上げプロジェクト（**Agentic RAG カスタマーサポート**）の実装リポジトリです。
特徴はひとつだけ——**回答の自己検証**です。検索できれば原文を引用して答え、検索できなければ決して捏ねず、有人対応へフォールバックします。

```
ユーザーの質問 → 意図分類（classify_intent ツール、受付トリアージ）
  ├─ kb       → ローカル検索で TopK チャンク取得 → チャンク注入 → 引用付きで回答（[n]）
  │             → 文単位の自己検証（引用の存在 + チャンク重複）
  │             ├─ 合格 → citations イベント + 根拠パネル
  │             ├─ 不合格 → 失敗理由をフィードバックして 1 回再回答（C038 ループ）→ 再不合格 → 有人対応へ
  │             └─ 検索ゼロ → 「ナレッジベースにありません」と正直に回答（捏ねない・自動転送しない）
  ├─ ticket   → create_ticket でチケット発行し記録を残す → 有人フォローアップ
  ├─ handoff  → 直接有人対応へ（セッション終了、以後の自動返信なし）
  ├─ chitchat → 短い世間話（KB 検索なし）
  └─ unknown  → 1 回だけ明確化を問い直す → それでも不明 → 有人対応へ
```

書中の ChromaDB の記述は**ローカル単語頻度ベクトル検索**（純 stdlib、CJK bigram + コサイン類似度、ネットワークなしで動作、同等能力の教学向け実装）に置き換えています。
オーケストレーションは v2 から **LangGraph StateGraph** を使用しています（書籍 ch12 のフレームワークに整合：5 ルーティング、検証・再回答の条件エッジ、有人転送の収口、すべてグラフ内に実装）。

## クイックスタート

```bash
# バックエンド（キーなし・ネットワークなしで全グリーン）
pip install -e ".[dev]"
pytest -q                                    # 110 件のテスト

# オフラインデモ（LLM_MODE=mock、分岐マーカー語で駆動、キー一切不要）
python -m cs_support_agent                   # 127.0.0.1:8803

# フロントエンド
cd frontend
npm install --registry=https://registry.npmmirror.com
npm run dev                                  # 127.0.0.1:5803（/api は 8803 にプロキシ）

# live モード：.env.example を .env にコピーし、OpenAI 互換の 3 点セットを記入（LLM_MODE=live）
```

mock モードのデモ用発話：`商品の返品はどうすればいいですか？`（引用付き回答）· `賞与はいつ支払われますか？`（検索結果なし）
· `部署のプリンターが壊れたので修理チケットを登録してください`（チケット発行）· `えっと、あの件です`×2（明確化 → 有人転送）· `有人対応にしてください`。

## 3 分岐フォールバック（書籍第 12 章のガードレール。すべて実装済み + live 冒煙テスト済み）

| 分岐 | トリガー | 動作 | live 実測（MiniMax-M3） |
|---|---|---|---|
| 検索結果なし | 検索最高スコア < 0.12 | 固定文面で正直に回答 + 有人転送を尋ねる。LLM を呼ばず捏ねない | 「賞与」→ 資料がないと正直に告知 ✓ |
| 意図不明 | unknown で 1 回の明確化でも不明 | 固定文面 + 自動で有人転送 | 明確化 → 再質問 → ended ✓ |
| 検証不合格 | 文に引用なし / 範囲外の引用 / チャンク重複 < 0.3 | 失敗理由を返して 1 回再回答 → 再不合格で有人転送。欠陥回答は絶対に出さない | 実モデルの言い換えを阻止 → フィードバックして再回答 ✓ |
| 意図=有人転送 | classify_intent = handoff | 生成ラウンドを起こさず直接収口 | 転送後のメッセージは遮断 ✓ |

**引用の鉄律**：回答中の [n] は必ず今回の検索で返されたチャンクを指すこと。各実質文と引用先チャンクの
bigram 重複率は ≥ 0.3。捏ねるより「わかりません。有人対応に切り替えます」と答えるほうが良い。live 実測の回答サンプル：

> 商品は受領後 7 日以内なら返品を申請できます [1]。また、商品は元のパッケージのまま付属品が揃っている必要があります [1]。
> 送料について、品質問題以外の返品の送料は購入者負担となります [1]。

## 構成

```text
src/cs_support_agent/
├── config.py        # env 組み立て、fail-fast（LLM_MODE 必須。live は 3 点セットのどれかが欠けても起動拒否）
├── llm.py           # LLMClient プロトコル + LiveLLM（<think> 剥離 / wire そのまま返却）+ FakeLLM テスト用スタブ
├── mock_llm.py      # MockLLM オフラインデモ用スタブ（分岐マーカー語）
├── store.py         # SQLite 薄い DAO（sessions/messages/kb_articles/tickets）
├── kb.py            # ★ 検索器：CJK bigram 単語頻度ベクトル + コサイン TopK + ヒット閾値
├── kb_seed.py       # 架空の FAQ 16 件（アフターサービス/アカウント/経費精算/一般。給与は意図的に未カバー=検索ゼロのデモ枠）
├── verify.py        # ★ 引用検証器：文レベルの引用存在 + チャンク重複。失敗は拒否
├── agent/
│   ├── prompts.py   # ペルソナ「杉杉」+ 引用規律 + チャンク注入 + 固定フォールバック文面
│   ├── tools.py     # classify_intent / answer_with_citations / create_ticket / handoff_to_human
│   ├── graph.py     # ★ サポートフローグラフ：5 ルーティング + 検証・再回答の条件エッジ + 有人転送をグラフ化（12 ノードの StateGraph）
│   └── support.py   # サポート Agent の配線層（SSE キュー バイパス、グラフはデーモンスレッドで実行）
└── api/routes.py    # REST + SSE（M05 フロントエンドの唯一の消費面）
frontend/            # React 18 + TS：チャット画面（引用パネル）/ ナレッジベース画面 / チケット画面
```

## ガードレール一覧

- 有人転送後、セッションは `handed_off` になり、以降のメッセージは error イベントで遮断され、自動返信しません；
- セッションのターン上限は 20（上限到達時は LLM を呼ばず、有人転送で収口）。1 ターンのツールループは ≤4；
- 検索/LLM の例外はすべて `error` イベントに変換し、セッションはクラッシュしません；
- KB ターンの回答はストリーミングバッファし、検証合格後にのみ送出します（思考連鎖 reasoning はそのまま送出可、回答は不可）；
- ナレッジベースの 16 件はすべて架空です（スプルーステック/制度の数字/400 番号）。ファイル先頭に示意である旨を注記しています。

## 検収

```bash
pytest -q                        # 110 passed、キーなし・ネットワークなし
python -m cs_support_agent       # mock オフラインデモ可能（8803）
cd frontend && npm run build     # tsc + vite ビルド通過
```

機能の全体像は [docs/functions/function-tree.md](docs/functions/function-tree.md) を参照（6 モジュールすべて稼働済み）。

## 関連書籍と章マッピング

> 同一ケースリポジトリを以後ほかの書籍に接続する場合は、この節の下に書籍小節を追加します。

### 書籍 1『図解AIエージェント：ゼロから始めるマルチシナリオアプリケーション開発』（巻四）

- 書稿の位置づけ：xr-know-015。第 12 章本文のコードブロックが本リポジトリの `source=` アンカーに紐づく
- 対応バージョン：`v2.0.0-20261006`（registry 凍結タグ。コードはこれを基準）

| 章 | 章題 | 対応ソースファイル |
| :--- | :--- | :--- |
| 12 | スマートカスタマーサポート | `frontend/src/api.ts` + `frontend/src/pages/Chat.tsx` + `frontend/src/pages/Knowledge.tsx` + `frontend/src/pages/Tickets.tsx` + `src/cs_support_agent/agent/graph.py` + `src/cs_support_agent/agent/prompts.py` + `src/cs_support_agent/agent/support.py` + `src/cs_support_agent/agent/tools.py` + `src/cs_support_agent/api/routes.py` + `src/cs_support_agent/config.py` + `src/cs_support_agent/kb.py` + `src/cs_support_agent/kb_seed.py` + `src/cs_support_agent/llm.py` + `src/cs_support_agent/main.py` + `src/cs_support_agent/mock_llm.py` + `src/cs_support_agent/store.py` + `src/cs_support_agent/verify.py` |
