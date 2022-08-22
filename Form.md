## Конструкція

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
| | | | | | Unallowed caracters |Любиш вводити заборонені знаки? Аяяй | 
| Мобільний номер | Integer | +38 (0ХХ) ХХХ-ХХ-ХХ* | digits 0 to 9; | 9 (0 of country code is not counted) | пустое поле | Щось не так :( | 
| | | | | | присутні символи, відмінні від цифр | |
| | | | | | менше 12 цифр (Для України) | | 
| | | | | | Two subsequent zeros at the border between Country Code and Operator Code ![Phone](https://github.com/scholokov/qax-portal-2/blob/main/drive/image-20210501-072938.png?raw=true)| | 
|Email | String | Email | uppercase and lowercase English letters A to Z and a to z; digits 0 to 9; special characters .+-_()@ |≤ 50 | input value is not corresponding to the comparing example|Невірний формат email адреси. Правильний формат: username@gmail.com |
| | | | | | >upper limit | Воу воу, забагато | 
| Як зручно з вами зв'язатися? | select | Як зручно з вами зв'язатися? | Телефон Telegram | | don't choose | Оберіть один з пунктів |
|<Коментар>| String | Коментар |No restrictions | ≤ 500 | >upper limit | Воу воу, забагато | 




