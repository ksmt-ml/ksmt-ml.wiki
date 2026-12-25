# MCTS для подбора параметров cvc5

Код и подробное описание: [PR #4 — Monte Carlo Tree Search](https://github.com/ksmt-ml/ksmt-ml/pull/4), [docs/mcts-search-provider-ru.md](https://github.com/ksmt-ml/ksmt-ml/blob/main/docs/mcts-search-provider-ru.md).

## Что мы сделали

Мы добавили новый способ подбора конфигураций cvc5 — **MCTS (Monte Carlo Tree Search)** — и сравнили его с обычным случайным поиском.

MCTS строит конфигурацию как дерево решений. Сначала он выбирает перспективные ветки по результатам уже проведённых replay, затем пробует новые варианты и возвращает измерения обратно в дерево. Поэтому он использует прошлые запуски для выбора следующих кандидатов, а не просто случайно меняет параметры.

## Как проверяли

Использовали cvc5 1.3.4 и замороженные replay-профили TSA:

- 4 профиля использовались для поиска;
- 4 других профиля оставили для финальной проверки переноса результата;
- запускали 5 seeds: `17, 23, 31, 41, 53`;
- на каждом seed MCTS и Random получали по 100 whole-workload evaluations;
- default baseline измеряли трижды, finalist на holdout проверяли также трижды;
- parallel campaign использовала максимум 18 workers.

Параметр `normalizedCost` показывает стоимость candidate относительно default:

```text
normalizedCost = candidateCost / defaultCost
```

Чем меньше, тем лучше.

Для сравнения MCTS и Random считали improvement отдельно на каждом seed:

```text
improvement = (RandomCost − MCTSCost) / RandomCost
```

Если improvement положительный, MCTS нашёл более дешёвую конфигурацию, чем Random при том же seed и бюджете. Если отрицательный — Random оказался лучше.

## Что получилось

![MCTS против Random: improvement и holdout speedup](https://private-user-images.githubusercontent.com/16594125/758071370-d3455773-f6c2-4a57-9d9b-d49f30a35c34.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTgxNTkyNTUsIm5iZiI6MTc5ODE1ODk1NSwicGF0aCI6Ii8xNjU5NDEyNS83NTgwNzEzNzAtZDM0NTU3NzMtZjZjMi00YTU3LTlkOWItZDQ5ZjMwYTM1YzM0LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNjEyMjUlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjYxMjI1VDAwMzU1NVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTU5OGE3ZTQwZTFiNWE0MWY2YTExZDk3NjFkYjZiMzYxYWZlNDhkMjRhYTNlMTVjYTIyNGI0ZmE0NTMxMmU5Y2EmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JnJlc3BvbnNlLWNvbnRlbnQtdHlwZT1pbWFnZSUyRnBuZyJ9.FKtcKPDOniKqQY9OlGm0_lWAX9sJYF09RcfpMlMdEAo)

Верхняя панель показывает improvement MCTS против Random на каждом seed. Пунктирная линия — порог H1: **median improvement не ниже +5%**. Нижняя панель показывает holdout speedup против default baseline; линия `1,0×` — отсутствие ускорения. [Интерактивная версия графика](mcts-improvement.html).

| Seed | Random final cost | MCTS final cost | Improvement vs Random | MCTS holdout speedup |
|---|---:|---:|---:|---:|
| 17 | 0,8081 | 1,3761 | −70,29% | 1,0411× |
| 23 | 1,4375 | 1,3169 | +8,38% | 0,9242× |
| 31 | 1,3084 | 1,1523 | +11,93% | 1,0466× |
| 41 | 1,5462 | 1,3356 | +13,62% | 0,9213× |
| 53 | 1,2878 | 1,3292 | −3,22% | 1,0105× |

**Итог по развитию поиска:** median improvement MCTS составил **+8,38%**, поэтому порог H1 пройден. MCTS обыграл Random на 3 seeds из 5, но результат сильно различается между запусками.

**Итог по переносу на новые профили:** median holdout speedup у MCTS равен **1,0105×**. Это почти отсутствие ускорения. При этом все finalists были корректными, wrong answers — 0.

## Что это значит

MCTS выглядит интересным кандидатом для дальнейшего исследования: на development он в среднем находит более удачные конфигурации, чем Random. Но это ещё не доказательство практической пользы: найденное преимущество плохо переносится на holdout, а полный запуск TSA мы не измеряли.

`random-seed17` был выполнен до основной параллельной волны как smoke run. Если исключить его, median improvement MCTS остаётся около **+10,16%**, но median holdout speedup падает до **0,9673×**. Поэтому положительный перенос на holdout считаем не подтверждённым.

Это предварительный replay-level эксперимент на одном источнике профилей. Для сильного вывода нужны независимые workload groups, больше seeds, доверительные интервалы и отдельное измерение end-to-end запусков TSA.
