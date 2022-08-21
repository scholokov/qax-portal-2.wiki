# Конструкція

## Назва форми 

### Поля: 

Ім'я 

Мобільний номер

Email 

Як зручно з вами зв'язатися? 
(випадаючий список з можливістю вибору):   
Телефон 

Telegram

Коментар

- [ ] Відмітка   

Кнопка <Докладніше>  

Кнопка <Відправити>

### Вимоги Мобільний номер: 

Поле складається з кількох секцій: +YYY ZZZ ХX-ХХ-ХХ 

YYY - Country code

ZZZ - Operator code

XX-XX-XX - Abonent code 

Формат поля і величина допустимих символів по кожній з секцій варюються в залежності від country code selected. 

### Контент та поля форми: 

| Element                      | Content           |
|------------------------------|-------------------| 
| <Відправити> | Відправити | 
| Назва форми | Записатися на курс | 
| Відмітка | "Погоджуюсь відправити мої контакти менеджеру QAX Camp. Конфіденційно. Без спаму." | 
| Як зручно з вами зв'язатися? | (випадаючий список з можливістю вибору): Телефон Telegram |
| Post submission text | Дякуємо ! Ми сконтактуємо найближчим часом ! | 

### Fields & Error Msg 

| Field  | Type | Lables | Allowed Characters | Number of Characters | Error message_Criteria | Error message_TEXT (Future sprints) |
|--------|------|------|------|------|------|------|    
|Ім'я|String|Ім’я*|uppercase and lowercase English, Ukrainian & Russian letters; digits 0 to 9; special characters '`- space|≤ 50|пустое поле|Це поле є обов'язковим|   
