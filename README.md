# Лабораторная работа №6-7. 

Взаимодействие с пользовательским 
интерфейсом и State в Jetpack Compose. Написание автоматических тестов

## Цель работы:

Познакомиться с понятием состояния (state) в Android-приложениях и научиться 
использовать его в интерфейсе с помощью Jetpack Compose. В результате 
лабораторной работы будет создано приложение калькулятор чаевых (Tip Time), 
которое автоматически рассчитывает сумму чаевых. Изучить автоматизированные 
тесты в Android.
  
___
## Теоретическая часть

**State** — это изменяемые данные приложения (ввод пользователя, выбор элементов, 
результаты вычислений).

## Примеры **state**:
* вводимый текст;
* состояние кнопки;
* системные сообщения.

## Примеры состояния в Android-приложениях:

* Сообщение об отсутствии интернет-соединения;
* Текст, вводимый в форму регистрации;
* **State** кнопки: не нажата / нажата / выполняет действие.

___

## Примеры кода

```kotlin
 @Test
    fun calculate_20_percent_tip(){
        composeTestRule.setContent {
            Tip_Time_ThemeTheme() {
                Surface(modifier = Modifier.fillMaxSize()){
                    TipTimeLayout()
                }
            }
        }
        composeTestRule.onNodeWithText("Bill Amount")
            .performTextInput("10")
        composeTestRule.onNodeWithText("Tip Percentage")
            .performTextInput("20")
        val expectedTip = NumberFormat.getCurrencyInstance().format(2)
        composeTestRule.onNodeWithText("Tip Amount: $expectedTip").assertExists(
            "No node with this text was found."
        )
    }
```
## Автор
Шмаль Иван Максимович
## Группа
ИСП-232
## Лицензия
Проект создан в учебных целях.
