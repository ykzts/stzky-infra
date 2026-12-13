# Immich

## 概要

Immich関連サービスのCompose設定です。

## 起動される子サービス

- `immich-server`
- `immich-machine-learning`
- `database` (PostgreSQL)
- `redis` (Valkey)

## 環境変数

`.env.example` をコピーして `.env` を作成し、各変数の説明に従って値を設定してください。

```bash
cp .env.example .env
```

必須・任意の区別およびデフォルト値は `.env.example` 内のコメントを参照してください。

## 公開ホスト

- `photos.stzky.com` (Caddy経由)

## 公開ポート

- ホストポートの直接公開なし
- Caddyから `immich-server:2283` にリバースプロキシ

## メトリクス

`IMMICH_TELEMETRY_INCLUDE=all` により、`immich-server:8081` (API) と `immich-server:8082` (microservices) でPrometheus形式のメトリクスを公開し、GrafanaスタックのAlloyが収集します。

`IMMICH_HOST=0.0.0.0` は、同梱の `@opentelemetry/exporter-prometheus` が既定値 `::` から `http://:::8081/` という不正なURLを組み立て、すべてのリクエストに400を返す問題の回避策です。このためAPIもIPv4のみで待ち受けます。上流でIPv6アドレスが括弧付きで扱われるようになったら削除してください。

## ファイル

- Compose定義: `compose.yaml`
- 環境変数テンプレート: `.env.example`
- テスト用上書き: `compose.test.yaml`
