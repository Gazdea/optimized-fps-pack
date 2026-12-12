# Optimized fps 1.21.1

packwiz-пак. Клиенты в Prism получают обновления автоматически при каждом запуске игры.

- `pack.toml` — точка входа, её URL прописан в Pre-launch command инстанса.
- `mods/*.pw.toml` — метаданные модов со ссылками на CDN Modrinth/CurseForge.
- `mods/*.jar`, `resourcepacks/**`, `config/**` — файлы, которых нет на CDN: раздаются с этого сайта.
- `options.txt` и `servers.dat` помечены `preserve = true` — установятся один раз и больше не перезаписываются.

## Публикация

1. Репозиторий на GitHub (можно приватный, но Pages для приватных требует платного плана → проще публичный).
2. Settings → Pages → Source: `Deploy from a branch`, ветка `main`, папка `/ (root)`.
3. Проверить `https://Gazdea.github.io/optimized-fps-pack/pack.toml`.
4. В инстансе pre-launch: `"$INST_JAVA" -jar packwiz-installer-bootstrap.jar https://Gazdea.github.io/optimized-fps-pack/pack.toml`.

## Обновление пака

Пересобрать `dist/` (`build_mrpack.py` → `make_packwiz.py`), затем `git add -A && git commit && git push`.
Клиенты подхватят изменения при следующем запуске.
