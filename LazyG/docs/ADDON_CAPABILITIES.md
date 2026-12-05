# Каталог возможностей WoW-аддонов и способов получения игровых данных

Назначение: живой технический справочник проекта LazyG и будущих независимых Windows-движков ротаций. Записываем **конкретную функцию, её источник, доступность через Lua-мост, ограничения и проверку в игре**. Не путать: (1) данные, вычисленные аддоном, (2) данные, доступные другому Lua-аддону, (3) данные, реально переданные в Windows по RGB, (4) результат теста в игре.

## Условные статусы
- **SOURCE** — существование механизма проверено в исходнике архивной версии.
- **BRIDGE-POSSIBLE** — технически можно прочитать через отдельный Lua-адаптер, но совместимость/экспорт не проверены в игре.
- **PARTIAL** — значение имеет дополнительные условия либо может быть недостоверным/недоступным.
- **UNKNOWN** — источник или фактический способ передачи ещё не подтверждён.
- **GAME-VERIFIED** — только при наличии конкретного пользовательского лога/теста с версией.
- Для любых полей Windows-телеметрии различать **known / unknown / stale**; отсутствующее значение не означает ноль, false или «готово».

## BetterAssistant — WoW Forever

**Проверенный архив:** `BetterAssistant.zip`, `BetterAssistant/BetterAssistant.toc`: `Version 1.3.0-forever`, `Interface 16001`, автор MarinaKZ. Изучены `BetterAssistant.lua`, `Keybinds.lua`, `CooldownManager.lua`, `RangeCheck.lua`. Это отдельная версия под Forever: не переносить WoW 3.3.5 API. **Статус:** SOURCE; реальное соединение с новой Windows-программой не тестировалось.

**Важный принцип:** BetterAssistant не предоставляет собственный подтверждённый структурированный RGB-протокол передачи всех игровых параметров. Другой Lua-аддон потенциально может найти его основной Frame и читать поля/методы, а для Windows необходим **собственный транспорт**. Внешний пример: [WoWHACv5/BetterAssistantProvider.lua](https://github.com/WoWHAC/WoWHACv5/blob/main/src/Providers/BetterAssistantProvider.lua), но этот провайдер ожидает `GetMainIconReadiness()`, которого в загруженном архиве BetterAssistant нет; прямую совместимость **НЕ считать доказанной**.

### BA-01 — Текущая рекомендация / currentSpellID
- **Источник:** `BetterAssistant/BetterAssistant.lua`: `DefinitelyNotHekili:UpdateSpellTexture(spellID)` присваивает `self.currentSpellID = spellID`; `GetNextSpell()` выбирает прежде всего автоатаку по классу при включённой настройке `autoAttackEnabled`.
- **Как получить:** Lua-мост находит существующий основной Frame BetterAssistant (с проверкой его характерных полей и методов), читает `core.currentSpellID`; затем собственным кодеком отправляет ID в Windows. Не путать с глобальной переменной: `DefinitelyNotHekili` в данном файле — локальное имя основного Frame.
- **Проверки:** `type(id) == "number"`, валидность и актуальность Frame, включённость аддона, наличие цели, свежесть сообщения. Рекомендация ≠ возможность успешного каста.
- **Ограничение:** `GetNextSpell()` не является универсальной DPS-ротацией, а `currentSpellID` — не перечень всех доступных спеллов.
- **Статус:** SOURCE / BRIDGE-POSSIBLE / GAME-UNTESTED.

### BA-02 — Готовность / IsSpellReady(spellID, ignoreUsability)
- **Источник:** `BetterAssistant.lua`: `DefinitelyNotHekili:IsSpellReady` вызывает `addon.IsAutoAttackActive(spellID)`, проверяет `issecretvalue(active)`, затем `self:IsSpellUsable(spellID)`; возвращает `(ignoreUsability or isUsable) and not notEnoughResource`.
- **Как получить:** потенциальный вызов `core:IsSpellReady(spellID, false)` через Lua-мост; передавать результат вместе с пометкой происхождения/качеством.
- **Проверки:** spellID положительный и известный; `ignoreUsability=false` для обычного решения; секретность результата; ресурс; отдельные **cooldown/GCD**, доступность цели, дистанция, цель каста и статус ауры; не делать вывод «готово» только из этой функции. Сама `IsSpellReady` **не делает независимой полной проверки cooldown/GCD**.
- **Дополнительно:** `UpdateVisibility()` проверяет конфигурацию, target, alive, `autoAttackInRange`, наличие оружия и готовность; `UpdateSpellIcon()` применяет `C_Spell.GetSpellCooldownDuration(spellID,true)` к альфе иконки. Димминг — сложный визуальный итог, не отдельное числовое поле cooldown.
- **Статус:** SOURCE / PARTIAL / GAME-UNTESTED.

### BA-03 — Привязка клавиши / keybind
- **Источник:** `Keybinds.lua`: `GetBindingKey(command)`, сбор кнопок actionbar, отображение через `M.Update(core,scale)` и `GetDisplay(core.currentSpellID,...)`. Исходник WoWHACv5 `BetterAssistantProvider.lua` независимо реализует поиск клавиши по SpellID, слотам, макросам и action bars.
- **Как получить:** в Lua-мосте строить `spellID -> action slot -> hotkey` по реальным назначениям кнопок; не считать отображённый текст универсальным публичным API. Отдельно проверять макросы, страницы панелей, ElvUI/Bartender/Dominos, модификаторы.
- **Проверки:** однозначное соответствие ID/override/rank, поддерживаемая клавиша, отсутствие конфликтов, актуальность при `UPDATE_BINDINGS` и смене панелей. Нельзя отправлять ввод по неизвестной/неоднозначной кнопке.
- **Статус:** SOURCE / PARTIAL / GAME-UNTESTED.

### BA-04 — Здоровье игрока и цели
- **Источник:** `BetterAssistant.lua`: `UnitHealthPercent(unit, false, data.defensiveCurve)` в защитных условиях; `UnitHealthPercent("player", false, addon.PERCENT_CURVE)` для debug; `UnitHealthPercent("target", false, addon.PERCENT_CURVE)` для debug-надписи.
- **Как получить:** вызывать допустимый WoW API из Lua-моста или получать доступное значение/текст из соответствующего Frame; **в текущей версии универсальное числовое поле `playerHP` / `targetHP` для внешней программы не обнаружено**.
- **Проверки:** секретность/тип значения в бою, существование unit, отдельные пороги; UI-текст не считать надёжным числовым интерфейсом. Пример «HP < 20%» нельзя объявить реализуемым до игрового теста доступа.
- **Статус:** SOURCE / PARTIAL / GAME-UNTESTED.

### BA-05 — Количество врагов в радиусе
- **Источник:** `BetterAssistant.lua`: `UpdateNameplateCounter()` перебирает `nameplate1`…`nameplate40`, фильтрует `UnitExists`, `not UnitIsDead`, `UnitCanAttack`, опционально `UnitAffectingCombat`; использует `addon.range.GetRange("player",unit)`, сравнивает с `nameplateCounterRange`, затем `self.nameplateCountText:SetText(count)`.
- **Как получить:** предпочтительно повторно вычислять в Lua-мосте по проверенной логике и передавать число + порог/фильтр; альтернативно читать текст счётчика только как диагностическую подсказку. В архиве счётчик локален внутри функции и **не экспортируется отдельным числовым полем**.
- **Проверки:** счётчик должен быть включён; видимость и загруженность nameplates; фильтр combatOnly; доступность дальности (при неизвестной дальности функция подставляет 99); ошибки диапазона; значение не равно гарантированному числу всех NPC вокруг. Исходный fallback порога: `or 30`; фактический конфигурационный default проверять отдельно.
- **Статус:** SOURCE / PARTIAL / GAME-UNTESTED.

### BA-06 — Дальность/радиус
- **Источник:** `BetterAssistant.lua`: `IsSpellInRange(spellID,unit)`; `RangeCheck.lua`: `addon.range.GetRange`; резервно `C_Spell.IsSpellInRange`.
- **Как получить:** Lua-мост с отдельным полем range и признаком качества.
- **Проверки:** метод `IsSpellInRange` в некоторых ветках возвращает **true при отсутствии цели/доступных расстояний или nil от API**; поэтому true ≠ доказанная достижимость цели. Нужна проверка известности расстояния.
- **Статус:** SOURCE / PARTIAL / GAME-UNTESTED.

### BA-07 — Ресурсы, GCD, кулдауны
- **Источник:** `BetterAssistant.lua`: `UnitPowerPercent` для процентных ресурсов; `C_Spell.GetSpellCooldown(61304)` для GCD; `C_Spell.GetSpellCooldownDuration` для иконки; `C_Spell.GetSpellCharges` для зарядов.
- **Как получить:** отдельные поля состояния от Lua-моста, не извлекать проценты из прозрачности иконок.
- **Проверки:** защищённые/секретные значения, время timestamp и свежесть, начало/длительность cooldown, количество зарядов, ресурс для конкретного спелла; не экстраполировать визуальную шкалу в точное число.
- **Статус:** SOURCE / PARTIAL / GAME-UNTESTED.

### BA-08 — Прерывания и защитные рекомендации
- **Источник:** `BetterAssistant.lua`: `interruptSpellID`, `interruptFrame`, `defensivesFrames`, `defensivesSlotData`; `Keybinds.lua` зеркалит отображение этих рекомендаций и прозрачность.
- **Как получить:** читать конкретный активный слот/SpellID через Lua-мост, отдельно проверяя готовность/альфу и актуальные клавиши.
- **Проверки:** включённость опции, актуальность target/cast, readiness, cooldown/range/resource, вероятность секретных значений; рекомендация ≠ гарантированное нажатие или успех.
- **Статус:** SOURCE / PARTIAL / GAME-UNTESTED.

### BA-09 — Бафы, дебафы и стаки аур
- **Источник:** `CooldownManager.lua` и `AuraFamilies.lua` отслеживают настроенные ауры, их состояния/отображение.
- **Как получить:** исследовать конкретный способ чтения требуемой ауры, SpellID семейства и число стаков через Lua API; **наличие функции отображения аур не доказывает доступность точного количества стаков через мост**.
- **Проверки:** secret values в бою, ID рангов, caster, источник player/target, отсутствие ≠ недоступность, предшествующее успешное применение не гарантирует присутствующую ауру. Для Echo of Command x3 необходим отдельный игровой тест.
- **Статус:** SOURCE / PARTIAL / значение стаков UNKNOWN / GAME-UNTESTED.

## Другие источники (пока без переноса их возможностей в BetterAssistant)

### WoWHACv5
- `src/Providers/BetterAssistantProvider.lua`: внешний Lua-провайдер ищет Frame по характерным свойствам, читает `core.currentSpellID`, interrupt/defensive и бинды. **Несовместимость версий возможна:** ожидает `core:GetMainIconReadiness()`, которого нет в локальном архиве BetterAssistant.
- `src/Frames/PixelFrame.lua`: транспорт через семь физических пикселей (два дублированных пикселя данных + пять калибровочных). Это транспорт WoWHACv5, **не доказательство собственного RGB-протокола BetterAssistant**.
- Исходники: https://github.com/WoWHAC/WoWHACv5

### Ohara Aster / PixelRotation
- Архивы/EXE есть среди материалов проекта. Полный протокол, список передаваемых полей и совместимость с BetterAssistant в этом справочнике **ещё не верифицированы**. Не принимать гипотезы о чтении без трассировки исходника/декодера.

## Шаблон следующей записи
### XX-NN — Название возможности
- **Аддон / версия / клиент WoW / архив:** …
- **Источник:** точный `путь/файл.lua`, функция, поле, API …
- **Получение:** откуда читает Lua-мост; что именно уходит в Windows …
- **Проверки:** типы, секретность, доступность, время, условия, поведение при unknown …
- **Ограничения / риски:** …
- **Доказательство:** source / unit-test / CI / игровой лог с датой …
- **Статус:** SOURCE / BRIDGE-POSSIBLE / PARTIAL / UNKNOWN / GAME-VERIFIED.
- **Следующий эксперимент:** …

## История обновлений
- 2026-12-05 (точное UTC-время не установлено): создан справочник; добавлены девять первичных записей BetterAssistant, сравнение WoWHACv5, ограничения по транспорту/secret values. Исходный код приложений не изменён.
