# AI Closet Inventory — системный анализ выбора одежды

2026 · 1 курс · Прикладная экономика · личный учебный репозиторий

**Выполнены лабораторные работы №1–4.** В проекте исследуется, как человек выбирает одежду из своего гардероба перед выходом. Цель владельца — подобрать подходящий комплект за 10 минут или быстрее и выйти вовремя. Будущее приложение AI Closet Inventory в границы исследуемой системы не входит.

## Лабораторные работы

| № | Работа и пояснительная записка | Основные материалы |
| --- | --- | --- |
| 1 | [Границы и цель системы](lab1_boundaries_ai_closet_inventory/README.md) | [Контекстная диаграмма](lab1_boundaries_ai_closet_inventory/docs/02-context-diagram.md) · [Наблюдения](lab1_boundaries_ai_closet_inventory/docs/01-system-boundary.md) |
| 2 | [Структура и дерево целей](https://github.com/vib-system-analysis/sa-2026-pe1-nord1sback/blob/c09403b6a89922ceb834bf162464aa443404e798/lab2_goal_tree_morphological_analysis_ai_closet_inventory/README.md) | [Декомпозиция](https://github.com/vib-system-analysis/sa-2026-pe1-nord1sback/blob/c09403b6a89922ceb834bf162464aa443404e798/lab2_goal_tree_morphological_analysis_ai_closet_inventory/docs/01-structuring-methods.md) · [Дерево целей](https://github.com/vib-system-analysis/sa-2026-pe1-nord1sback/blob/c09403b6a89922ceb834bf162464aa443404e798/lab2_goal_tree_morphological_analysis_ai_closet_inventory/docs/02-goal-tree-measurable.md) · [Конфликт целей](https://github.com/vib-system-analysis/sa-2026-pe1-nord1sback/blob/c09403b6a89922ceb834bf162464aa443404e798/lab2_goal_tree_morphological_analysis_ai_closet_inventory/docs/03-conflict-and-evidence.md) |
| 3 | [Процесс «как есть»](https://github.com/vib-system-analysis/sa-2026-pe1-nord1sback/blob/ea9964f23f11cee9c7a79c4dc6b4d44bb88b0187/lab3_process/README.md) | [Схема процесса](https://github.com/vib-system-analysis/sa-2026-pe1-nord1sback/blob/ea9964f23f11cee9c7a79c4dc6b4d44bb88b0187/lab3_process/clothing-as-is.svg) · [Модель BPMN](https://github.com/vib-system-analysis/sa-2026-pe1-nord1sback/blob/ea9964f23f11cee9c7a79c4dc6b4d44bb88b0187/lab3_process/clothing-as-is.bpmn) |
| 4 | [Граф связей и матрица](https://github.com/vib-system-analysis/sa-2026-pe1-nord1sback/blob/c3017622c3ab4aa99de4db78a499f506fb60397e/lab4_graph/README.md) | [Граф](https://github.com/vib-system-analysis/sa-2026-pe1-nord1sback/blob/c3017622c3ab4aa99de4db78a499f506fb60397e/lab4_graph/results/graph.svg) · [Матрица смежности](https://github.com/vib-system-analysis/sa-2026-pe1-nord1sback/blob/c3017622c3ab4aa99de4db78a499f506fb60397e/lab4_graph/adjacency.csv) · [Граф без проверки комплекта](https://github.com/vib-system-analysis/sa-2026-pe1-nord1sback/blob/c3017622c3ab4aa99de4db78a499f506fb60397e/lab4_graph/results/graph_without_F.svg) |

Материалы №1 находятся в `main`. Для работ №2–4 в таблице указаны версии на момент составления обзора. Обсуждение и последующие правки доступны в [PR №4 по ЛР №2](https://github.com/vib-system-analysis/sa-2026-pe1-nord1sback/pull/4), [PR №5 по ЛР №3](https://github.com/vib-system-analysis/sa-2026-pe1-nord1sback/pull/5) и [PR №6 по ЛР №4](https://github.com/vib-system-analysis/sa-2026-pe1-nord1sback/pull/6).

## Что показали наблюдения

| Ситуация | Время выбора | Выход относительно плана |
| --- | ---: | --- |
| Сборы на работу | 9 минут | Вовремя |
| Поход в магазин в дождь | 7 минут | На 3 минуты позже |
| Сборы на день рождения | 18 минут | На 5 минут позже |

**Быстрый выбор одежды сам по себе не гарантирует своевременный выход.** В двух случаях из трёх владелец уложился в 10 минут, но только в одном одновременно вышел вовремя. Медиана времени выбора составила 9 минут. Эти результаты относятся только к трём описанным эпизодам.

## Как связаны результаты работ

- **Дерево целей** помогает отделить скорость выбора от своевременности выхода. Дополнительная примерка может повысить уверенность в выборе, но требует времени. Владелец сам решает, когда остановиться.
- **Модель BPMN** показывает, в какой момент приходится вернуться к поиску вещей. Например, когда дождь усилился, владелец заменил обувь и верхнюю одежду.
- **Граф связей** содержит 10 вершин и 17 дуг. Если убрать вершину F (примерка и проверка), в модели исчезает путь от гардероба к окончательному выбору. При исключении зеркала или совета близкого этот путь сохраняется.

<details>
<summary>Дополнительные материалы по границам системы</summary>

- [Заинтересованные стороны](lab1_boundaries_ai_closet_inventory/docs/03-stakeholders.md)
- [Допущения и вопросы](lab1_boundaries_ai_closet_inventory/docs/04-assumptions-and-questions.md)
- [Решения по границе](lab1_boundaries_ai_closet_inventory/docs/05-boundary-decisions.md)
- [Глоссарий](lab1_boundaries_ai_closet_inventory/docs/06-glossary.md)
- [Краткое резюме](lab1_boundaries_ai_closet_inventory/docs/07-boundary-summary.md)
- [Описание темы проекта](lab1_boundaries_ai_closet_inventory/project/project-brief.md)

</details>
