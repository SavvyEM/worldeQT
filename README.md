![Word Puzzle — C++ · Qt Widgets](.github/project-cover.svg)

У игрока пять попыток, чтобы угадать слово из четырёх букв. После каждой попытки игра отмечает совпадения и сохраняет найденные позиции.

## Игровая логика

[GameLogic.cpp](GameLogic.cpp) выбирает слово и проверяет догадки. [mainwindow.cpp](mainwindow.cpp) связывает игровую логику с полем ввода и таблицей результатов.

## Запуск

Откройте [wordle1.pro](wordle1.pro) в Qt Creator. Перед сборкой проверьте ресурс `:/words.txt` — по этому пути игра загружает словарь.

---

[← SavvyEM](https://github.com/SavvyEM)
