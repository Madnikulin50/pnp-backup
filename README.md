# pnp-backup

Агент резервного копирования платформы Lowcode: источники (fs/saas/kubernetes), движки (archive/restic/kopia), назначения (minio/local/nfs/sftp/smb/rclone/webdav), vault, restore drills, аудит покрытия.

Образ: `docker.io/madnikulin50/pnp-backup:<tag>` (имя не меняется при переезде из монорепы).

## Отладка в IDE

Готовые конфигурации в репозитории: GoLand — `.run/backup.run.xml` (откройте каталог репозитория как проект, запустите «backup (debug)»), VSCode — `.vscode/launch.json` (F5, delve).

1. Скопируйте `.env.example` в `.env` (в git не попадает) и заполните: `AGENT_SHARED_SECRET`/`TOKEN` — из `.env` нужного стенда (`docker-conf/<стенд>/.env` монорепы), `LOWCODE_API` — origin платформы: GoLand `http://localhost:3333` или стенды test9 `:28083`, test11 `:28084`, test13 `:28088`, test14 `:28089`.
2. Запускайте под отладчиком — env подхватывается из `.env` (VSCode) или из конфигурации (GoLand).
3. Отладка с правкой SDK: временный `replace github.com/madnikulin50/pnp-agent-sdk => ../pnp-agent-sdk` в `go.mod` (не коммитить; CI проверяет отсутствие replace).

## Сборка и тесты

Требуется Go 1.25 и Docker.

```bash
make test        # go test ./...
make build-linux # бинарь в bin/backup-agent
make ddebug      # локальный образ pnp-backup:dev
```

## Локальный запуск

```bash
make minio-up                      # MinIO (API :9000, консоль :9001, minioadmin/minioadmin)
docker compose up -d backup        # агент на :8087
```

Подключение к платформе — один из способов:

- `TOKEN` — JWT, сминченный из живой сессии (см. `compose/mint-token.mjs`);
- `AGENT_SHARED_SECRET` — самоэнролл на `<платформа>/api/agents/enroll` (режим по умолчанию, если TOKEN не задан).

Остальные параметры — через env/флаги, см. `main.go` (`--api` — адрес платформы).

## Провижининг платформы

`compose/apply.mjs` создаёт namespace backup (модули, страницы, цепочки). Запуск:

```bash
API_BASE=http://<платформа>/api node compose/apply.mjs
```

## Релиз

Пуш тега `vX.Y.Z` → GitHub Actions собирает образ и публикует `pnp-backup:X.Y.Z` + `:latest` в Docker Hub. Действий в других репозиториях не требуется.

## Разработка с изменением SDK

Временный `replace github.com/madnikulin50/pnp-agent-sdk => ../pnp-agent-sdk` в `go.mod` (не коммитить; CI проверяет отсутствие replace). См. [pnp-agent-sdk](../pnp-agent-sdk) README.
