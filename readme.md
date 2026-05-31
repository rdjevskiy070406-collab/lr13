<div align="center">

# Отчет

</div>

<div align="center">

## Практическая работа №13

</div>

<div align="center">

## Обработка жестов

</div>

**Выполнил:**  
жевский Константин 
**Курс:** 2  
**Группа:** ИНС-б-о-24-1

**Проверил:**   
Потапов И.Р. 

---

### Цель работы

Изучить механизмы обработки сенсорных жестов в Android. Научиться создавать собственные обработчики для распознавания свайпов (смахиваний) и других движений пальца по экрану. Интегрировать обработку жестов в игровое приложение, разрабатываемое в рамках практических работ.



### Ход работы
1. Создадим новый проект minesweeper.
Пропишем коды в файлах cell_background.xml и activity_main.xml (фон для клеток + разметка игрового поля 5×5):

<div align="center">

![img.png](img.png)

</div>

<div align="center">

*Рисунок 1. Код cell_background.xml*

</div> 

<div align="center">

![img_1.png](img_1.png)

</div>

<div align="center">

*Рисунок 2. Код activity_main.xml*

</div>

2.  Создадим новый Java-класс с именем OnSwipeTouchListener.
Реализуем в нём интерфейс View.OnTouchListener и добавим внутренний класс GestureListener, наследующий от GestureDetector.SimpleOnGestureListener, как показано в теоретической части.
Убедимся, что конструктор класса принимает Context и создаёт GestureDetector.
Переопределим методы onSwipeRight(), onSwipeLeft(), onSwipeTop(), onSwipeBottom() как пустые (они будут переопределяться при использовании).



Код OnSwipeTouchListener.java:

<pre>
package com.example.minesweeper;

import android.content.Context;
import android.view.GestureDetector;
import android.view.MotionEvent;
import android.view.View;

public class OnSwipeTouchListener implements View.OnTouchListener {

    private final GestureDetector gestureDetector;

    public OnSwipeTouchListener(Context context) {

        gestureDetector =
                new GestureDetector(
                        context,
                        new GestureListener()
                );
    }

    @Override
    public boolean onTouch(View v, MotionEvent event) {

        return gestureDetector.onTouchEvent(event);
    }

    private final class GestureListener
            extends GestureDetector.SimpleOnGestureListener {

        private static final int SWIPE_THRESHOLD = 100;

        private static final int SWIPE_VELOCITY_THRESHOLD = 100;

        @Override
        public boolean onDown(MotionEvent e) {

            return true;
        }

        @Override
        public boolean onSingleTapConfirmed(MotionEvent e) {

            onTap();

            return true;
        }

        @Override
        public boolean onDoubleTap(MotionEvent e) {

            onDoubleClick();

            return true;
        }

        @Override
        public void onLongPress(MotionEvent e) {

            onLongTouch();
        }

        @Override
        public boolean onScroll(
                MotionEvent e1,
                MotionEvent e2,
                float distanceX,
                float distanceY) {

            onScrolling(distanceX, distanceY);

            return true;
        }

        @Override
        public boolean onFling(
                MotionEvent e1,
                MotionEvent e2,
                float velocityX,
                float velocityY) {

            float diffX = e2.getX() - e1.getX();

            float diffY = e2.getY() - e1.getY();

            if (Math.abs(diffX) > Math.abs(diffY)) {

                if (Math.abs(diffX) > SWIPE_THRESHOLD
                        && Math.abs(velocityX)
                        > SWIPE_VELOCITY_THRESHOLD) {

                    if (diffX > 0) {

                        onSwipeRight();

                    } else {

                        onSwipeLeft();
                    }

                    return true;
                }

            } else {

                if (Math.abs(diffY) > SWIPE_THRESHOLD
                        && Math.abs(velocityY)
                        > SWIPE_VELOCITY_THRESHOLD) {

                    if (diffY > 0) {

                        onSwipeBottom();

                    } else {

                        onSwipeTop();
                    }

                    return true;
                }
            }

            return false;
        }
    }

    public void onSwipeRight() { }

    public void onSwipeLeft() { }

    public void onSwipeTop() { }

    public void onSwipeBottom() { }

    public void onTap() { }

    public void onLongTouch() { }

    public void onDoubleClick() { }

    public void onScrolling(
            float distanceX,
            float distanceY) { }
}
</pre>

3. Создадим GameActivity.java, и внём получим ссылку на View, который будет отслеживать жесты.

Код GameActivity.java:

<pre>
package com.example.minesweeper;

import androidx.appcompat.app.AppCompatActivity;

import android.os.Bundle;

import com.example.razrabotka_lr1.R;

public class GameActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_game);
    }
}
</pre>

4. Пропишем код в MainActivity.java:

<pre>
package com.example.minesweeper;

import androidx.appcompat.app.AppCompatActivity;

import android.graphics.Color;
import android.os.Bundle;
import android.view.Gravity;
import android.widget.GridLayout;
import android.widget.TextView;
import android.widget.Toast;

import com.example.razrabotka_lr1.R;

public class MainActivity extends AppCompatActivity {

    private GridLayout gameGrid;

    private TextView[][] cells = new TextView[5][5];

    @Override
    protected void onCreate(Bundle savedInstanceState) {

        super.onCreate(savedInstanceState);

        setContentView(R.layout.activity_main);

        gameGrid = findViewById(R.id.gameGrid);

        createGameField();
    }

    private void createGameField() {

        for (int row = 0; row < 5; row++) {

            for (int col = 0; col < 5; col++) {

                TextView cell = new TextView(this);

                cell.setWidth(150);

                cell.setHeight(150);

                cell.setGravity(Gravity.CENTER);

                cell.setTextSize(24);

                cell.setBackgroundResource(
                        R.drawable.cell_background);

                GridLayout.LayoutParams params =
                        new GridLayout.LayoutParams();

                params.setMargins(8,8,8,8);

                cell.setLayoutParams(params);

                final int currentRow = row;

                final int currentCol = col;

                cell.setOnTouchListener(
                        new OnSwipeTouchListener(this) {

                            @Override
                            public void onTap() {

                                openCell(
                                        currentRow,
                                        currentCol
                                );
                            }

                            @Override
                            public void onSwipeTop() {

                                setFlag(
                                        currentRow,
                                        currentCol
                                );
                            }

                            @Override
                            public void onSwipeBottom() {

                                removeFlag(
                                        currentRow,
                                        currentCol
                                );
                            }

                            @Override
                            public void onLongTouch() {

                                highlightCell(
                                        currentRow,
                                        currentCol
                                );
                            }

                            @Override
                            public void onDoubleClick() {

                                resetCell(
                                        currentRow,
                                        currentCol
                                );
                            }

                            @Override
                            public void onScrolling(
                                    float distanceX,
                                    float distanceY) {

                                cell.setAlpha(0.7f);
                            }
                        });

                cells[row][col] = cell;

                gameGrid.addView(cell);
            }
        }
    }

    private void openCell(int row, int col) {

        cells[row][col].setText("1");

        cells[row][col]
                .setBackgroundColor(Color.WHITE);

        Toast.makeText(
                this,
                "Клетка открыта",
                Toast.LENGTH_SHORT
        ).show();
    }

    private void setFlag(int row, int col) {

        cells[row][col].setText("🚩");

        cells[row][col]
                .setBackgroundColor(Color.YELLOW);

        Toast.makeText(
                this,
                "Флаг установлен",
                Toast.LENGTH_SHORT
        ).show();
    }

    private void removeFlag(int row, int col) {

        cells[row][col].setText("");

        cells[row][col]
                .setBackgroundResource(
                        R.drawable.cell_background);

        Toast.makeText(
                this,
                "Флаг убран",
                Toast.LENGTH_SHORT
        ).show();
    }

    private void highlightCell(int row, int col) {

        cells[row][col]
                .animate()
                .rotation(10)
                .setDuration(100)
                .withEndAction(() ->

                        cells[row][col]
                                .animate()
                                .rotation(0)
                );

        Toast.makeText(
                this,
                "Долгое нажатие",
                Toast.LENGTH_SHORT
        ).show();
    }

    private void resetCell(int row, int col) {

        cells[row][col].setText("");

        cells[row][col]
                .setBackgroundResource(
                        R.drawable.cell_background);

        cells[row][col].setAlpha(1f);

        Toast.makeText(
                this,
                "Клетка сброшена",
                Toast.LENGTH_SHORT
        ).show();
    }
}
</pre>

<div align="center">

![img_2.png](img_2.png)

</div>

<div align="center">

*Рисунок 3. Код activity_game.xml*

</div> 

5. Выведем результат приложения:

<div align="center">

![img_3.png](img_3.png)

</div>

<div align="center">

*Рисунок 4. Результат приложения*

</div> 

### Вывод
В ходе практической работы были изучены механизмы обработки сенсорных жестов в Android. Было реализовано распознавание свайпов с использованием GestureDetector и создан универсальный обработчик OnSwipeTouchListener для управления элементами интерфейса.
В процессе работы были рассмотрены сенсорные события, способы их обработки через OnTouchListener, а также методы GestureDetector для распознавания различных жестов, включая свайпы, касания и прокрутку. Полученные знания были применены для перемещения объектов на экране с помощью жестов пользователя.

1. **Вопрос 1: Что такое MotionEvent? Какие основные типы событий (actions) в нём существуют?** 
MotionEvent — это объект, который содержит информацию о сенсорном событии на экране. Основные типы событий: ACTION_DOWN (касание), ACTION_MOVE (движение пальца) и ACTION_UP (отпускание).

2.  **Вопрос 2: Для чего используется класс GestureDetector? В чём его преимущество перед обработкой сырых MotionEvent?**
GestureDetector используется для упрощённого распознавания сложных жестов, таких как свайпы, двойные касания и долгие нажатия. Его преимущество в том, что он сам анализирует последовательность MotionEvent и избавляет от необходимости вручную обрабатывать все движения.

3.  **Вопрос 3: Какой метод GestureDetector отвечает за распознавание быстрого смахивания (свайпа)? Какие параметры он принимает?**
За распознавание быстрого смахивания отвечает метод onFling(), который принимает начальное и конечное событие MotionEvent (e1 и e2), а также скорость движения по осям velocityX и velocityY.

4. **Вопрос 4: Зачем в методе onDown() необходимо возвращать true?**
Метод onDown() должен возвращать true, чтобы система понимала, что жест будет обрабатываться дальше и другие события не игнорировались.

5. **Вопрос 5: Как отличить горизонтальный свайп от вертикального? Какие параметры для этого используются?** 
Горизонтальный и вертикальный свайп различаются по сравнению разницы координат X и Y между начальной и конечной точкой жеста.

6. **Вопрос 6: Что такое пороговые значения (threshold) и зачем они нужны при распознавании жестов?** 
Пороговые значения (threshold) нужны для отсечения случайных или слишком мелких движений, чтобы распознавались только реальные жесты.

7. **Вопрос 7: Как заставить View реагировать на сенсорные события? Какой слушатель для этого используется?**
Чтобы View реагировал на касания, используется слушатель OnTouchListener, который перехватывает сенсорные события.

8. **Вопрос 8: Какие ещё жесты можно распознать с помощью GestureDetector? Назовите не менее трёх.** 
С помощью GestureDetector также можно распознавать такие жесты, как двойное нажатие, долгое нажатие и прокрутка.
