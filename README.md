# Metro Tycoon Hub

Автофарм-хаб для **LINE UP! Metro Tycoon** (GameId `10769361895`).

## Запуск

```lua
loadstring(game:HttpGet("https://is.gd/metrohub", true))()
```

Вставляй в консоль исполнителя (execute) прямо в игре. Меню открывается на **Right Shift**.

- `ride` — поездки, `work` — задания (Guide / Lost / Quiz / Order), `build` — стройка, `trains`, `stations`, `landmarks`, `tiers`, `repair`, `claim`, `useItems`
- `antiAfk` — не выкидывает за бездействие
- `rejoin` — возврат после перезахода и телепорта

Настройки сохраняются в `MetroHub/settings.json`, статистика — в `MetroHub/state.json`.

Остановить: `getgenv().MT_STOP()`.
