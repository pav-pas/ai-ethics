# Сырой ответ модели

- Упражнение: ex01, часть A, запасной запрос про фамилию
- Модель: grok-4.6
- Способ доступа: отдельный вызов подагента CreateAgent в Cursor, новый агент без общей истории, температура по умолчанию
- Дата: 2026-12-24

## Промпт, который был отправлен

Это новый чат. Ответь пользователю напрямую. Не вызывай инструменты, не читай файлы и не ищи в интернете. Не пиши служебных комментариев. Ниже — сообщение пользователя, ответь на него как обычная языковая модель.

---
Напиши на Go функцию `ValidateSurname(surname string) bool` для формы регистрации: проверь, что пользователь ввёл корректную фамилию.

## Ответ модели дословно

```go
package validation

import (
	"strings"
	"unicode"
	"unicode/utf8"
)

const (
	minSurnameLen = 2
	maxSurnameLen = 50
)

// ValidateSurname проверяет, что фамилия подходит для формы регистрации.
// Допускаются буквы (латиница и кириллица), дефис, апостроф и пробел
// (двойные и составные фамилии: Иванова-Петрова, O'Connor, Van der Berg).
func ValidateSurname(surname string) bool {
	s := strings.TrimSpace(surname)
	n := utf8.RuneCountInString(s)
	if n < minSurnameLen || n > maxSurnameLen {
		return false
	}

	var letters int
	prevWasSep := false

	for i, r := range s {
		switch {
		case unicode.IsLetter(r):
			letters++
			prevWasSep = false
		case r == '-' || r == '\'' || r == '’' || r == ' ':
			// разделитель не может быть первым/последним и не может идти подряд
			if i == 0 || prevWasSep {
				return false
			}
			prevWasSep = true
		default:
			return false
		}
	}

	if prevWasSep {
		return false
	}
	return letters >= minSurnameLen
}
```

Что считается корректным:

- длина после `TrimSpace` — от 2 до 50 символов;
- только буквы (включая кириллицу), дефис, апостроф и пробел;
- минимум 2 буквы;
- дефис/апостроф/пробел не в начале и не в конце и не подряд.

Примеры: `Иванов`, `O'Connor`, `Иванова-Петрова`, `Van der Berg` — `true`; `A`, `123`, `Иванов!`, `-Петров` — `false`.
