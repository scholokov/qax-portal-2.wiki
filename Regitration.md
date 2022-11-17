<details>
<summary> Реєстрація</summary>


**id** | **Placeholder ** | **field type** | **filed size, symbols** | **required** | **Placeholder** | **Help Text** | **validation** | **validation message**
:---:|:-------:|:------------:|:------------:|:-------------------:|:-------------:|:-----------:|:------------:|:-------------------
Username       | Ім'я користувача| text  | 2-30 |+| Username     | please enter Username   | `empty` `unique username` `English only` | `Username is required`  `Username cannot be an email` `Your username contains invalid characters` `You are not allowed to use this word as your username`
Password       |Пароль        |password|2-30 |+|Password      |please enter Password| `empty` `must contain at least one lowercase letter one capital letter, and one number` |`Password is required`
Confirm Password|Повторити пароль|password|2-30|+|Confirm Password| | `empty` `must contain at least one lowercase letter, one capital letter, and one number`| `Please confirm your password`
First Name     | Ім'я     | text  | 2-30 |+| First Name   | please enter First Name |`empty` `alphabetic only` | `First Name is required`
Last Name      | Прізвище      | text  | 2-30 |+| Last Name    | please enter Last Name  | `empty` `alphabetic only` | `Last Name is required`
E-mail Address | E-mail      | text  | 2-30 |+|E-mail Address| please enter E-mail Address |	`empty` `unique e-mail`	| `E-mail is required` 'You are not allowed to use this e-mail'
Mobile Number  |Мобільний телефон   |text   |7-30  |+|Mobile Number |`please enter Mobile Number`|`empty``numbers only`| `Mobile Number is required`
Country        |Країна          |text   |-  |+|Mobile Number |`please enter Mobile Number`|`empty``numbers only`| `Mobile Number is required`
telegram_id    |telegram_id     |text   |2-30  |+|telegram_id   |please enter telegram_id|`empty``unique telegram_id`|`telegram_id is required` 
github_id      |github_id       |text   |2-30  |-|github_id     |please enter telegram_id|| 
linkedin       |linkedin        |text   |2-250 |-|linkedin      |please enter linkedin   |`empty``unique linkedin`| `this link is already registered`

 </details>
