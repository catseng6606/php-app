# PHP Docker 環境

## 啟動

```bash
docker compose up -d
```

啟動後瀏覽器開啟 http://localhost:8081

## 停止

```bash
docker compose down
```

## 重新建置

```bash
docker compose build --no-cache
docker compose up -d
```

## 進入容器

```bash
docker compose exec web bash
```

## Composer

```bash
docker compose exec web composer --version
```

## 目錄結構

```
├── compose.yaml         # Docker 服務定義
├── Dockerfile           # PHP 映像建置
└── src/                 # 程式碼目錄
    └── index.php        # 進入點
```
