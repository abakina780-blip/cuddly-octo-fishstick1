# cuddly-octo-fishstick1
Крассворд 
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Педиатрический кроссворд</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            max-width: 1000px;
            margin: 0 auto;
            padding: 20px;
            background-color: #f0f8ff;
            color: #333;
        }
        
        h1 {
            text-align: center;
            color: #2c7873;
            margin-bottom: 10px;
        }
        
        .subtitle {
            text-align: center;
            color: #6c757d;
            margin-bottom: 30px;
        }
        
        .container {
            display: flex;
            flex-wrap: wrap;
            gap: 30px;
            justify-content: center;
        }
        
        .crossword-container {
            flex: 1;
            min-width: 300px;
        }
        
        .questions-container {
            flex: 1;
            min-width: 300px;
            background-color: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }
        
        .crossword {
            display: grid;
            grid-template-columns: repeat(12, 30px);
            grid-template-rows: repeat(12, 30px);
            gap: 2px;
            margin-bottom: 20px;
        }
        
        .cell {
            width: 30px;
            height: 30px;
            border: 1px solid #999;
            display: flex;
            align-items: center;
            justify-content: center;
            background-color: white;
            position: relative;
        }
        
        .cell input {
            width: 100%;
            height: 100%;
            border: none;
            text-align: center;
            font-size: 16px;
            font-weight: bold;
            text-transform: uppercase;
            background: transparent;
        }
        
        .cell input:focus {
            outline: none;
            background-color: #e6f7ff;
        }
        
        .cell-number {
            position: absolute;
            top: 1px;
            left: 2px;
            font-size: 10px;
            color: #2c7873;
        }
        
        .black {
            background-color: #333;
        }
        
        .correct {
            background-color: #d4edda;
        }
        
        .incorrect {
            background-color: #f8d7da;
        }
        
        .questions h3 {
            color: #2c7873;
            border-bottom: 1px solid #dee2e6;
            padding-bottom: 5px;
        }
        
        .question-list {
            margin-bottom: 20px;
        }
        
        .question-item {
            margin-bottom: 10px;
            padding: 5px;
        }
        
        .question-number {
            font-weight: bold;
            color: #2c7873;
        }
        
        .controls {
            display: flex;
            gap: 10px;
            margin-top: 20px;
        }
        
        button {
            padding: 10px 15px;
            background-color: #2c7873;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
            transition: background-color 0.3s;
        }
        
        button:hover {
            background-color: #1f5c58;
        }
        
        #message {
            margin-top: 15px;
            padding: 10px;
            border-radius: 5px;
            text-align: center;
            font-weight: bold;
        }
        
        .success {
            background-color: #d4edda;
            color: #155724;
        }
        
        .error {
            background-color: #f8d7da;
            color: #721c24;
        }
        
        @media (max-width: 768px) {
            .container {
                flex-direction: column;
            }
            
            .crossword {
                grid-template-columns: repeat(12, 25px);
                grid-template-rows: repeat(12, 25px);
            }
            
            .cell {
                width: 25px;
                height: 25px;
            }
            
            .cell input {
                font-size: 14px;
            }
        }
    </style>
</head>
<body>
    <h1>Медицинский кроссворд по педиатрии</h1>
    <p class="subtitle">Заполните все клетки, используя подсказки справа</p>
    
    <div class="container">
        <div class="crossword-container">
            <div class="crossword" id="crossword">
                <!-- Кроссворд будет сгенерирован с помощью JavaScript -->
            </div>
            
            <div class="controls">
                <button id="checkBtn">Проверить ответы</button>
                <button id="resetBtn">Очистить все</button>
                <button id="hintBtn">Показать подсказку</button>
            </div>
            
            <div id="message"></div>
        </div>
        
        <div class="questions-container">
            <div class="questions">
                <h3>По горизонтали:</h3>
                <div class="question-list" id="horizontalQuestions">
                    <!-- Вопросы по горизонтали -->
                </div>
                
                <h3>По вертикали:</h3>
                <div class="question-list" id="verticalQuestions">
                    <!-- Вопросы по вертикали -->
                </div>
            </div>
        </div>
    </div>

    <script>
        // Определение структуры кроссворда
        const crosswordData = {
            // Определяем черные клетки (координаты [row, col])
            blackCells: [
                [0,0], [0,1], [0,2], [0,3], [0,4], [0,5], [0,6], [0,7], [0,8], [0,9], [0,10], [0,11],
                [1,0], [1,3], [1,7], [1,11],
                [2,0], [2,3], [2,7], [2,11],
                [3,0], [3,3], [3,7], [3,11],
                [4,0], [4,3], [4,7], [4,11],
                [5,0], [5,3], [5,7], [5,11],
                [6,0], [6,3], [6,7], [6,11],
                [7,0], [7,3], [7,7], [7,11],
                [8,0], [8,3], [8,7], [8,11],
                [9,0], [9,3], [9,7], [9,11],
                [10,0], [10,3], [10,7], [10,11],
                [11,0], [11,1], [11,2], [11,3], [11,4], [11,5], [11,6], [11,7], [11,8], [11,9], [11,10], [11,11]
            ],
            
            // Определяем слова
            words: [
                // Горизонтальные слова
                {
                    id: 1,
                    direction: 'horizontal',
                    row: 1,
                    col: 1,
                    length: 2,
                    clue: 'Аббревиатура острого респираторного заболевания',
                    answer: 'ОРЗ'
                },
                {
                    id: 2,
                    direction: 'horizontal',
                    row: 1,
                    col: 4,
                    length: 3,
                    clue: 'Врожденный вывих этого сустава часто встречается у новорожденных',
                    answer: 'ТБС' // тазобедренный сустав
                },
                {
                    id: 3,
                    direction: 'horizontal',
                    row: 1,
                    col: 8,
                    length: 3,
                    clue: 'Острое инфекционное заболевание с характерной сыпью',
                    answer: 'КОРЬ'
                },
                {
                    id: 4,
                    direction: 'horizontal',
                    row: 2,
                    col: 1,
                    length: 2,
                    clue: 'Плановая ... детей проводится для оценки развития',
                    answer: 'ПВК' // профилактический врачебный контроль
                },
                {
                    id: 5,
                    direction: 'horizontal',
                    row: 2,
                    col: 4,
                    length: 3,
                    clue: 'Детский врач',
                    answer: 'ПЕД'
                },
                {
                    id: 6,
                    direction: 'horizontal',
                    row: 2,
                    col: 8,
                    length: 3,
                    clue: 'Заболевание, вызываемое гемолитическим стрептококком',
                    answer: 'СКАР'
                },
                {
                    id: 7,
                    direction: 'horizontal',
                    row: 3,
                    col: 1,
                    length: 2,
                    clue: 'Один из основных показателей здоровья новорожденного',
                    answer: 'ВЕС'
                },
                {
                    id: 8,
                    direction: 'horizontal',
                    row: 3,
                    col: 4,
                    length: 3,
                    clue: 'Врожденное отсутствие пигментации',
                    answer: 'АЛЬБ'
                },
                {
                    id: 9,
                    direction: 'horizontal',
                    row: 3,
                    col: 8,
                    length: 3,
                    clue: 'Острое вирусное заболевание с поражением слюнных желез',
                    answer: 'СВИН'
                },
                {
                    id: 10,
                    direction: 'horizontal',
                    row: 4,
                    col: 1,
                    length: 2,
                    clue: 'Искусственная ... обеспечивает дыхание при реанимации',
                    answer: 'ВЛ'
                },
                {
                    id: 11,
                    direction: 'horizontal',
                    row: 4,
                    col: 4,
                    length: 3,
                    clue: 'Состояние, связанное с недостатком витамина D',
                    answer: 'РАХИ'
                },
                {
                    id: 12,
                    direction: 'horizontal',
                    row: 4,
                    col: 8,
                    length: 3,
                    clue: 'Острое кишечное заболевание',
                    answer: 'ДИЗА'
                },
                {
                    id: 13,
                    direction: 'horizontal',
                    row: 5,
                    col: 1,
                    length: 2,
                    clue: 'Метод оценки состояния новорожденного',
                    answer: 'АПГ'
                },
                {
                    id: 14,
                    direction: 'horizontal',
                    row: 5,
                    col: 4,
                    length: 3,
                    clue: 'Воспаление легких',
                    answer: 'ПНЕВ'
                },
                {
                    id: 15,
                    direction: 'horizontal',
                    row: 5,
                    col: 8,
                    length: 3,
                    clue: 'Детская инфекция с симптомом "лающего" кашля',
                    answer: 'КРУП'
                },
                {
                    id: 16,
                    direction: 'horizontal',
                    row: 6,
                    col: 1,
                    length: 2,
                    clue: 'Патологическое состояние при тяжелых инфекциях',
                    answer: 'СЕПС'
                },
                {
                    id: 17,
                    direction: 'horizontal',
                    row: 6,
                    col: 4,
                    length: 3,
                    clue: 'Острое аллергическое состояние',
                    answer: 'ОТЕК'
                },
                {
                    id: 18,
                    direction: 'horizontal',
                    row: 6,
                    col: 8,
                    length: 3,
                    clue: 'Воспаление мозговых оболочек',
                    answer: 'МЕНИ'
                },
                {
                    id: 19,
                    direction: 'horizontal',
                    row: 7,
                    col: 1,
                    length: 2,
                    clue: 'Состояние повышенной реактивности организма',
                    answer: 'АЛЛ'
                },
                {
                    id: 20,
                    direction: 'horizontal',
                    row: 7,
                    col: 4,
                    length: 3,
                    clue: 'Синдром дыхательных расстройств',
                    answer: 'СДР'
                },
                {
                    id: 21,
                    direction: 'horizontal',
                    row: 7,
                    col: 8,
                    length: 3,
                    clue: 'Врожденный порок сердца',
                    answer: 'ДМП'
                },
                {
                    id: 22,
                    direction: 'horizontal',
                    row: 8,
                    col: 1,
                    length: 2,
                    clue: 'Острое нарушение мозгового кровообращения',
                    answer: 'ИНС'
                },
                {
                    id: 23,
                    direction: 'horizontal',
                    row: 8,
                    col: 4,
                    length: 3,
                    clue: 'Заболевание, связанное с нарушением обмена фенилаланина',
                    answer: 'ФКУ'
                },
                {
                    id: 24,
                    direction: 'horizontal',
                    row: 8,
                    col: 8,
                    length: 3,
                    clue: 'Острое гнойное воспаление',
                    answer: 'АБСЦ'
                },
                {
                    id: 25,
                    direction: 'horizontal',
                    row: 9,
                    col: 1,
                    length: 2,
                    clue: 'Патология желчевыводящих путей',
                    answer: 'ДЖВ'
                },
                {
                    id: 26,
                    direction: 'horizontal',
                    row: 9,
                    col: 4,
                    length: 3,
                    clue: 'Синдром дефицита внимания и гиперактивности',
                    answer: 'СДВ'
                },
                {
                    id: 27,
                    direction: 'horizontal',
                    row: 9,
                    col: 8,
                    length: 3,
                    clue: 'Заболевание, характеризующееся приступами судорог',
                    answer: 'ЭПИЛ'
                },
                {
                    id: 28,
                    direction: 'horizontal',
                    row: 10,
                    col: 1,
                    length: 2,
                    clue: 'Исследование электрической активности сердца',
                    answer: 'ЭКГ'
                },
                {
                    id: 29,
                    direction: 'horizontal',
                    row: 10,
                    col: 4,
                    length: 3,
                    clue: 'Воспаление почечных клубочков',
                    answer: 'ГЛОМ'
                },
                {
                    id: 30,
                    direction: 'horizontal',
                    row: 10,
                    col: 8,
                    length: 3,
                    clue: 'Острое вирусное заболевание с поражением печени',
                    answer: 'ГЕПА'
                },
                
                // Вертикальные слова
                {
                    id: 31,
                    direction: 'vertical',
                    row: 1,
                    col: 1,
                    length: 2,
                    clue: 'Процесс введения вакцины',
                    answer: 'ВП'
                },
                {
                    id: 32,
                    direction: 'vertical',
                    row: 1,
                    col: 2,
                    length: 2,
                    clue: 'Один из рефлексов новорожденного',
                    answer: 'РС'
                },
                {
                    id: 33,
                    direction: 'vertical',
                    row: 1,
                    col: 4,
                    length: 3,
                    clue: 'Патологическое состояние недоношенных детей',
                    answer: 'РДС'
                },
                {
                    id: 34,
                    direction: 'vertical',
                    row: 1,
                    col: 5,
                    length: 3,
                    clue: 'Врожденная патология обмена веществ',
                    answer: 'БОЛ'
                },
                {
                    id: 35,
                    direction: 'vertical',
                    row: 1,
                    col: 6,
                    length: 3,
                    clue: 'Состояние при недостаточности кровообращения',
                    answer: 'ШОК'
                },
                {
                    id: 36,
                    direction: 'vertical',
                    row: 1,
                    col: 8,
                    length: 3,
                    clue: 'Воспаление уха',
                    answer: 'ОТИТ'
                },
                {
                    id: 37,
                    direction: 'vertical',
                    row: 1,
                    col: 9,
                    length: 3,
                    clue: 'Острое инфекционное заболевание нервной системы',
                    answer: 'ПОЛИ'
                },
                {
                    id: 38,
                    direction: 'vertical',
                    row: 1,
                    col: 10,
                    length: 3,
                    clue: 'Детская инфекция с поражением нервной системы',
                    answer: 'СТОЛ'
                },
                {
                    id: 39,
                    direction: 'vertical',
                    row: 4,
                    col: 1,
                    length: 2,
                    clue: 'Метод оценки физического развития',
                    answer: 'ЦН'
                },
                {
                    id: 40,
                    direction: 'vertical',
                    row: 4,
                    col: 2,
                    length: 2,
                    clue: 'Показатель кислотно-щелочного состояния',
                    answer: 'КС'
                },
                {
                    id: 41,
                    direction: 'vertical',
                    row: 4,
                    col: 4,
                    length: 3,
                    clue: 'Врожденный гипотиреоз',
                    answer: 'КРЕТ'
                },
                {
                    id: 42,
                    direction: 'vertical',
                    row: 4,
                    col: 5,
                    length: 3,
                    clue: 'Состояние при избытке гормонов щитовидной железы',
                    answer: 'ТИР'
                },
                {
                    id: 43,
                    direction: 'vertical',
                    row: 4,
                    col: 6,
                    length: 3,
                    clue: 'Воспаление слизистой оболочки носа',
                    answer: 'РИН'
                },
                {
                    id: 44,
                    direction: 'vertical',
                    row: 4,
                    col: 8,
                    length: 3,
                    clue: 'Острое инфекционное заболевание с поражением кишечника',
                    answer: 'ДИЗ'
                },
                {
                    id: 45,
                    direction: 'vertical',
                    row: 4,
                    col: 9,
                    length: 3,
                    clue: 'Врожденная патология соединительной ткани',
                    answer: 'СИНД'
                },
                {
                    id: 46,
                    direction: 'vertical',
                    row: 4,
                    col: 10,
                    length: 3,
                    clue: 'Воспаление слизистой оболочки гортани',
                    answer: 'ЛАР'
                },
                {
                    id: 47,
                    direction: 'vertical',
                    row: 7,
                    col: 1,
                    length: 2,
                    clue: 'Метод искусственной вентиляции легких',
                    answer: 'ИВ'
                },
                {
                    id: 48,
                    direction: 'vertical',
                    row: 7,
                    col: 2,
                    length: 2,
                    clue: 'Один из основных показателей гомеостаза',
                    answer: 'РО'
                },
                {
                    id: 49,
                    direction: 'vertical',
                    row: 7,
                    col: 4,
                    length: 3,
                    clue: 'Синдром внезапной детской смерти',
                    answer: 'СВД'
                },
                {
                    id: 50,
                    direction: 'vertical',
                    row: 7,
                    col: 5,
                    length: 3,
                    clue: 'Заболевание, связанное с нарушением свертываемости крови',
                    answer: 'ГЕМ'
                },
                {
                    id: 51,
                    direction: 'vertical',
                    row: 7,
                    col: 6,
                    length: 3,
                    clue: 'Острое воспаление червеобразного отростка',
                    answer: 'АПП'
                },
                {
                    id: 52,
                    direction: 'vertical',
                    row: 7,
                    col: 8,
                    length: 3,
                    clue: 'Врожденная аномалия развития',
                    answer: 'ДЕФ'
                },
                {
                    id: 53,
                    direction: 'vertical',
                    row: 7,
                    col: 9,
                    length: 3,
                    clue: 'Заболевание, характеризующееся повышенной ломкостью костей',
                    answer: 'ОСТ'
                },
                {
                    id: 54,
                    direction: 'vertical',
                    row: 7,
                    col: 10,
                    length: 3,
                    clue: 'Воспаление слизистой оболочки бронхов',
                    answer: 'БРО'
                }
            ]
        };

        // Инициализация кроссворда
        document.addEventListener('DOMContentLoaded', function() {
            const crosswordElement = document.getElementById('crossword');
            const horizontalQuestionsElement = document.getElementById('horizontalQuestions');
            const verticalQuestionsElement = document.getElementById('verticalQuestions');
            const checkBtn = document.getElementById('checkBtn');
            const resetBtn = document.getElementById('resetBtn');
            const hintBtn = document.getElementById('hintBtn');
            const messageElement = document.getElementById('message');
            
            // Создаем сетку кроссворда
            for (let row = 0; row < 12; row++) {
                for (let col = 0; col < 12; col++) {
                    const cell = document.createElement('div');
                    cell.className = 'cell';
                    cell.dataset.row = row;
                    cell.dataset.col = col;
                    
                    // Проверяем, является ли клетка черной
                    const isBlack = crosswordData.blackCells.some(coord => 
                        coord[0] === row && coord[1] === col
                    );
                    
                    if (isBlack) {
                        cell.classList.add('black');
                    } else {
                        const input = document.createElement('input');
                        input.type = 'text';
                        input.maxLength = 1;
                        input.dataset.row = row;
                        input.dataset.col = col;
                        
                        // Добавляем обработчик для автоматического перехода к следующей клетке
                        input.addEventListener('input', function(e) {
                            if (this.value) {
                                moveToNextCell(this);
                            }
                        });
                        
                        // Добавляем обработчик для навигации с помощью клавиш
                        input.addEventListener('keydown', function(e) {
                            handleKeyNavigation(e, this);
                        });
                        
                        cell.appendChild(input);
                        
                        // Добавляем номер слова, если клетка является началом слова
                        const wordNumber = getWordNumber(row, col);
                        if (wordNumber) {
                            const numberSpan = document.createElement('span');
                            numberSpan.className = 'cell-number';
                            numberSpan.textContent = wordNumber;
                            cell.appendChild(numberSpan);
                        }
                    }
                    
                    crosswordElement.appendChild(cell);
                }
            }
            
            // Заполняем вопросы
            crosswordData.words.forEach(word => {
                const questionItem = document.createElement('div');
                questionItem.className = 'question-item';
                questionItem.innerHTML = `<span class="question-number">${word.id}.</span> ${word.clue}`;
                
                if (word.direction === 'horizontal') {
                    horizontalQuestionsElement.appendChild(questionItem);
                } else {
                    verticalQuestionsElement.appendChild(questionItem);
                }
            });
            
            // Функция для получения номера слова в клетке
            function getWordNumber(row, col) {
                for (const word of crosswordData.words) {
                    if (word.row === row && word.col === col) {
                        return word.id;
                    }
                }
                return null;
            }
            
            // Функция для перехода к следующей клетке
            function moveToNextCell(currentInput) {
                const row = parseInt(currentInput.dataset.row);
                const col = parseInt(currentInput.dataset.col);
                
                // Сначала пытаемся перейти вправо
                let nextCell = document.querySelector(`input[data-row="${row}"][data-col="${col + 1}"]`);
                if (nextCell) {
                    nextCell.focus();
                    return;
                }
                
                // Если справа нет клетки, переходим на следующую строку
                let nextRow = row + 1;
                let nextCol = 0;
                
                while (nextRow < 12) {
                    nextCell = document.querySelector(`input[data-row="${nextRow}"][data-col="${nextCol}"]`);
                    if (nextCell) {
                        nextCell.focus();
                        return;
                    }
                    
                    nextCol++;
                    if (nextCol >= 12) {
                        nextRow++;
                        nextCol = 0;
                    }
                }
            }
            
            // Функция для обработки навигации с помощью клавиш
            function handleKeyNavigation(e, input) {
                const row = parseInt(input.dataset.row);
                const col = parseInt(input.dataset.col);
                
                switch(e.key) {
                    case 'ArrowLeft':
                        e.preventDefault();
                        focusCell(row, col - 1);
                        break;
                    case 'ArrowRight':
                        e.preventDefault();
                        focusCell(row, col + 1);
                        break;
                    case 'ArrowUp':
                        e.preventDefault();
                        focusCell(row - 1, col);
                        break;
                    case 'ArrowDown':
                        e.preventDefault();
                        focusCell(row + 1, col);
                        break;
                    case 'Backspace':
                        if (!input.value) {
                            e.preventDefault();
                            // Если клетка пустая, переходим к предыдущей и удаляем ее значение
                            if (col > 0) {
                                focusCell(row, col - 1, true);
                            } else if (row > 0) {
                                focusCell(row - 1, 11, true);
                            }
                        }
                        break;
                }
            }
            
            // Функция для фокусировки на определенной клетке
            function focusCell(row, col, clearValue = false) {
                if (row >= 0 && row < 12 && col >= 0 && col < 12) {
                    const cell = document.querySelector(`input[data-row="${row}"][data-col="${col}"]`);
                    if (cell) {
                        cell.focus();
                        if (clearValue) {
                            cell.value = '';
                        }
                    }
                }
            }
            
            // Обработчик кнопки "Проверить ответы"
            checkBtn.addEventListener('click', function() {
                let allCorrect = true;
                let filledCells = 0;
                let totalCells = 0;
                
                // Сбрасываем все стили
                document.querySelectorAll('.cell').forEach(cell => {
                    cell.classList.remove('correct', 'incorrect');
                });
                
                // Проверяем каждое слово
                crosswordData.words.forEach(word => {
                    const wordCells = getWordCells(word);
                    let wordCorrect = true;
                    
                    for (let i = 0; i < word.length; i++) {
                        const cell = wordCells[i];
                        if (cell) {
                            const input = cell.querySelector('input');
                            if (input) {
                                totalCells++;
                                const expectedChar = word.answer[i].toUpperCase();
                                const actualChar = input.value.toUpperCase();
                                
                                if (actualChar === expectedChar) {
                                    cell.classList.add('correct');
                                    filledCells++;
                                } else if (actualChar) {
                                    cell.classList.add('incorrect');
                                    wordCorrect = false;
                                    allCorrect = false;
                                    filledCells++;
                                } else {
                                    wordCorrect = false;
                                    allCorrect = false;
                                }
                            }
                        }
                    }
                });
                
                // Показываем сообщение о результате
                if (allCorrect && filledCells === totalCells) {
                    messageElement.textContent = 'Поздравляем! Вы успешно разгадали кроссворд!';
                    messageElement.className = 'success';
                } else {
                    const percentage = Math.round((filledCells / totalCells) * 100);
                    messageElement.textContent = `Заполнено ${percentage}% кроссворда. Продолжайте в том же духе!`;
                    messageElement.className = filledCells > totalCells * 0.7 ? 'success' : 'error';
                }
            });
            
            // Обработчик кнопки "Очистить все"
            resetBtn.addEventListener('click', function() {
                document.querySelectorAll('.cell input').forEach(input => {
                    input.value = '';
                    input.parentElement.classList.remove('correct', 'incorrect');
                });
                messageElement.textContent = '';
                messageElement.className = '';
            });
            
            // Обработчик кнопки "Показать подсказку"
            hintBtn.addEventListener('click', function() {
                // Находим первое неверно заполненное или пустое слово
                for (const word of crosswordData.words) {
                    const wordCells = getWordCells(word);
                    let hasError = false;
                    let isEmpty = true;
                    
                    for (let i = 0; i < word.length; i++) {
                        const cell = wordCells[i];
                        if (cell) {
                            const input = cell.querySelector('input');
                            if (input) {
                                const expectedChar = word.answer[i].toUpperCase();
                                const actualChar = input.value.toUpperCase();
                                
                                if (actualChar && actualChar !== expectedChar) {
                                    hasError = true;
                                    break;
                                }
                                if (actualChar) {
                                    isEmpty = false;
                                }
                            }
                        }
                    }
                    
                    if (hasError || isEmpty) {
                        // Показываем подсказку для этого слова
                        messageElement.textContent = `Подсказка для слова №${word.id}: ${word.clue}`;
                        messageElement.className = 'success';
                        
                        // Подсвечиваем клетки этого слова
                        wordCells.forEach(cell => {
                            if (cell) {
                                cell.style.backgroundColor = '#fffacd';
                                setTimeout(() => {
                                    cell.style.backgroundColor = '';
                                }, 3000);
                            }
                        });
                        break;
                    }
                }
            });
            
            // Функция для получения всех клеток слова
            function getWordCells(word) {
                const cells = [];
                for (let i = 0; i < word.length; i++) {
                    let row, col;
                    
                    if (word.direction === 'horizontal') {
                        row = word.row;
                        col = word.col + i;
                    } else {
                        row = word.row + i;
                        col = word.col;
                    }
                    
                    const cell = document.querySelector(`.cell[data-row="${row}"][data-col="${col}"]`);
                    cells.push(cell);
                }
                return cells;
            }
        });
    </script>
</body>
</html>
