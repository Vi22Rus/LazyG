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


## TBC RetPal SealTwist Rotations — WoW Forever 1.60.1

**Архив:** `TBC_RetPal_SealTwist_Rotations.zip`. **Версия:** `2.8.7` (автор Cokenosugar-Nightslayer, GPL-3.0-or-later). **Критично:** в архиве две независимые версии: `TBC_RetPal_SealTwist_Rotations.toc` (Interface 16001) загружает **только** `ST_Forever.lua`; `TBC_RetPal_SealTwist_Rotations_TBC.toc` (Interface 20506) загружает `ST_RetQueue.lua` + `LibClassicSwingTimerAPI.lua` и другие библиотеки. **Нельзя использовать TBC COMBAT_LOG_EVENT_UNFILTERED/SWING_MISSED как доказательство работы этого API на Forever.**

**Статус:** SOURCE (архив проанализирован статически), GAME-UNTESTED. Исходник содержит самотесты/диагностику `STF._test` и боевые журналы, но реальных логов игрока и проверки надежности у нас нет. Движок отслеживает не обязательно фактические стаки: во время боя может выдавать **оценку по событиям**.

### RTP-F-01 — Событие белого удара / `PLAYER_SWING`
- **Источник:** `ST_Forever.lua`: `SafeRegister(STF,"PLAYER_SWING")`, обработчик `OnPlayerSwing(duration,swingType)` (~1942–1970), `SwingSpeed()` и `OnAttackSpeedChanged()`.
- **Как получить:** отдельный Lua-мост может самостоятельно зарегистрировать `PLAYER_SWING` и поддерживать `lastSwing`, `nextAt`, `speed` и тип MainHand; для интеграции возможен доступ к `_G.STRetQueue`, но внутреннее состояние в основном `local` и НЕ является готовым публичным API.
- **Проверки:** `issecretvalue` для `duration` и `swingType`, `Enum.PlayerSwingType.MainHand`; числовая скорость >0; таймаут/перекалибровка при смене оружия и скорости; возможны пропуски и дубликаты событий.
- **Ограничение:** `PLAYER_SWING` означает событие атаки, **не доказанное попадание**; отдельного результата hit/miss в этом событии код не получает.
- **Статус:** SOURCE / BRIDGE-POSSIBLE / PARTIAL / GAME-UNTESTED.

### RTP-F-02 — Выявление промаха по отсутствию изменений ауры
- **Источник:** `ST_Forever.lua`: `UNIT_AURA` на `player` → `auraWatch.onEvent(info)` (~1868), поля `addedAuras`, `updatedAuraInstanceIDs`, `removedAuraInstanceIDs`; `auraWatch.atSwing(at,last)` (~1895) → `TrackHit(seal,now,buffs,reports)` (~1917).
- **Механизм:** при активном Unsealed Wrath успешное сохранение Echo обычно соответствует **добавлению** бафа при 1-м стаке или **обновлению** при последующих; при трате стаков — **удалению**. Код сопоставляет событие с `PLAYER_SWING` во временном окне (примерно от `at-0.12s` до `last+0.12s`), избегает событий смены печати (`track.sealAt`); откладывает обработку примерно на 0.15 секунды. Если между событиями нет изменения ауры, `TrackHit` может **не засчитать этот удар в накопление**.
- **Важное уточнение:** это **косвенный вывод**, а не чтение прямого `SWING_MISSED` в Forever. Отсутствие баф-события может быть связано с другим эффектом/потерей события; если `UNIT_AURA` недоступен/полное обновление, код возвращает `nil` и может считать удар по умолчанию. UI-надпись `MISSED - stay on ...` из `EvaluateSwing` значит **твист не израсходовал стаки**, а не непременно прямой combat-log MISS.
- **Статус:** SOURCE / INFERRED-MISS / PARTIAL / GAME-UNTESTED.

### RTP-F-03 — Стаки Echo of Seal, в том числе 3/3 в бою
- **Источник:** `ST_Forever.lua`: `SEALS` содержит Echo spellIDs: Command=`1311703`, Righteousness=`1311704`, Fury=`1311701`, Justice=`1311705`, Light=`1328198`, Wisdom=`1328206`; `ECHO_DURATION=15`, `ECHO_MAX=3`; `PlayerAura`, `EchoStacks(key,now)` (~765), `StepEcho(echo,seal,now,store,spend)` (~1740), `TrackHit`.
- **Вне боя:** `C_UnitAuras.GetPlayerAuraBySpellID(echoID)`; когда доступно и не secret, читается `aura.applications` и `expirationTime`. Отсутствие ауры считается подтверждённым только при `trusted=true`.
- **В бою:** при скрытых аурах `EchoStacks()` использует `track.echo[sealKey]={n,exp}`; по событию `PLAYER_SWING` + корреляции `UNIT_AURA` увеличивает до 3 стаков либо списывает стаки другой печати, с истечением через 15 секунд.
- **Алгоритм:** `StepEcho` сначала обнуляет стаки других печатей при `spend`, потом добавляет к активной при `store`. Хранит отдельную оценку для разных печатей. Это **оценка, а не гарантированное фактическое значение в бою**.
- **Проверки:** наличие таланта `Unsealed Wrath`, действующая печать, срок давности, отсутствующие события, смена цели/печатей, источник доверия `aura` vs `tracked`; внешней программе передавать `stackCount`, `quality`, `timestamp`, `expiresAt`.
- **Статус:** SOURCE / PARTIAL / BRIDGE-POSSIBLE / GAME-UNTESTED.

### RTP-F-04 — Самопроверка/выбор алгоритма подсчёта по результатам боя
- **Источник:** `ST_Forever.lua`: `ECHO_RULES={"aura","extra","all"}`, `shadow`, `StartEchoCheck()`, `LogEchoCheck()`, `EchoRule()` (~1753–1858).
- **Механизм:** три параллельных варианта оценки: `aura` — учитывать изменения бафов на ударе; `extra` — считать повторный `PLAYER_SWING` возможной дополнительной атакой (Windfury); `all` — считать каждый удар. При выходе из боя сравнивает каждый вариант с реально читаемыми `aura.applications` и накапливает баллы в `STRetQueueDB.echoRule`; выбирает вариант с максимальным счётом.
- **Проверки:** подтверждать, что аура снова читаема, а счетчики ещё не истекли, учитывать задержку (~0.3s + повторы 0.7s) и возможные расхождения. Сравнение после боя не доказывает правильность каждого отдельного удара.
- **Статус:** SOURCE / ADAPTIVE-ESTIMATE / GAME-UNTESTED.

### RTP-F-05 — Текущая печать в бою, с привязкой к успешным кастам
- **Источник:** `ST_Forever.lua`: `CurrentSeal(now)`, `ScanSealAura()` (~703–760), `OnCastSucceeded(spellID)` и `UNIT_SPELLCAST_SUCCEEDED`; `track.seal`, `track.sealExp`, `track.sealAt`.
- **Механизм:** при доступных аурах определяет печать по SpellID/названию, в скрытом бою сохраняет последнюю известную печать, время истечения и сведения о подтверждённом событии каста. Краткое `graceUntil` исключает ложное исчезновение печати непосредственно после смены.
- **Проверки:** текущая печать может иметь качество `tracked` вместо `aura`; нельзя считать, что просто посланное внешней программой нажатие сменило печать.
- **Статус:** SOURCE / PARTIAL / GAME-UNTESTED.

### RTP-F-06 — Правила Seal Twist: три удара + один удар
- **Источник:** `ST_Forever.lua`: `TwistSeals()`, `ChooseNext()`, `PredictSwing()`, `SimSwing()`, `AdvanceSwings()`, `BuildQueue()` (~1092–1555).
- **Механизм:** базовая скорость оружия >=3.0 s: основной Seal of Command, печать разрядки Seal of Righteousness; быстрое оружие — наоборот. При трёх **оценённых** стаках основной печати планирует смену; удар печатью разрядки тратит Echo; затем возврат. Опция `twistBoth` позволяет двустороннюю схему. Оценка `PredictSwing` компенсирует до 2 пропущенных событий и затем прекращает предсказание.
- **Проверки:** обученность рангов, таланты/тип сборки, GCD, скорость, запас времени перед ударом, фактическое срабатывание смены, `known/unknown` стаков; не менять печати на основании устаревшей оценки.
- **Статус:** SOURCE / BRIDGE-POSSIBLE / GAME-UNTESTED.

### RTP-F-07 — Готовность кулдаунов и GCD при secret API
- **Источник:** `ST_Forever.lua`: `PollGCD()`, `GcdProbeSpell()`, `CooldownReady()`, `LearnCd()`, `TalentCd()`, `CdDuration()` (~795–930).
- **Механизм:** сначала проверяет `C_Spell.GetSpellCooldown`; если читаемы `startTime` и `duration` — точнее; если числовые поля secret, использует открытый `isActive`, время `UNIT_SPELLCAST_SUCCEEDED`, расчёт таланта и измеренную длительность предыдущих откатов; измерения хранит в `STRetQueueDB.learned`. Учитывает отдельные действия без GCD (например Judgement в данной версии).
- **Проверки:** `isActive` не сообщает точное время отката; помечать расчёт как `estimated`, контролировать момент успешного каста, не смешивать GCD и cooldown, сверять адаптивные замеры.
- **Статус:** SOURCE / PARTIAL / GAME-UNTESTED.

### RTP-F-08 — Отладка, доступное состояние и интеграция через Lua-мост
- **Источник:** `ST_Forever.lua`: `_G.STRetQueue = STF`, `STF.BuildQueue`, `STF.Debug`, `STF._test` (~1553–1555), `STRetQueueDB.log`, `diag.sealSource`, `diag.echoSource`.
- **Как получить:** другой Lua-аддон может найти `_G.STRetQueue` и пользоваться **только проверенными безопасными** методами. `STF._test` даёт доступ к `track.echo`, `live.stacks`, `swing` и является **внутренним диагностическим API**, не стабильным внешним контрактом. Более устойчивый подход — собственный адаптер с переносом принципа обработки разрешённых событий и явной телеметрией качества.
- **Проверки:** доступен ли Frame, типы полей, версия, пересоздание после `/reload`, ограничения protected API; `STRetQueueDB.log` хранит лишь короткую историю, не realtime-поток.
- **Статус:** SOURCE / BRIDGE-POSSIBLE / GAME-UNTESTED.

### RTP-TBC-01 — Прямой `SWING_MISSED` (только другая версия клиента)
- **Источник:** `Libs/LibClassicSwingTimerAPI/LibClassicSwingTimerAPI.lua`: `COMBAT_LOG_EVENT_UNFILTERED`, `SWING_DAMAGE`, `SWING_MISSED`, `PARRY`. Используется `ST_RetQueue.lua` через TBC TOC **Interface 20506**, НЕ через Forever TOC.
- **Вывод:** этот прямой combat-log способ **не переносить** на Forever без отдельного подтверждения наличия событий.
- **Статус:** SOURCE / TBC-ONLY.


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
- 2026-12-05 (точное UTC-время не установлено): статический аудит `TBC_RetPal_SealTwist_Rotations.zip` v2.8.7; добавлены девять Forever/TBC записей по `PLAYER_SWING`, корреляции `UNIT_AURA`, оценке Echo, промахам, самокалибровке, печатям, твистингу, GCD и внешнему мосту. Игровая проверка отсутствует.
- 2026-12-05 (точное UTC-время не установлено): создан справочник; добавлены девять первичных записей BetterAssistant, сравнение WoWHACv5, ограничения по транспорту/secret values. Исходный код приложений не изменён.
