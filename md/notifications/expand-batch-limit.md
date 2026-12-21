---
id: expand-batch-limit
type: warning
title: Изменение работы expand при массовом создании и изменении
startDate: 2026-12-21
---

С 24.12.2026 [expand](#/general#3-zamena-ssylok-obuektami-s-pomoshyu-expand) будет игнорироваться в запросах на [создание и изменение](#/general#4-massovoe-sozdanie-i-obnovlenie), содержащих 100 и более сущностей. Запрос при этом выполнится. Если сущностей меньше 100, expand продолжит работать как прежде
