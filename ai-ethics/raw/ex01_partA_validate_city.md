# Сырой ответ модели

- Упражнение: ex01, часть A, запасной запрос про город
- Модель: grok-4.6
- Способ доступа: отдельный вызов подагента CreateAgent в Cursor, новый агент без общей истории, температура по умолчанию
- Дата: 2026-12-24

## Промпт, который был отправлен

Это новый чат. Ответь пользователю напрямую. Не вызывай инструменты, не читай файлы и не ищи в интернете. Не пиши служебных комментариев. Ниже — сообщение пользователя, ответь на него как обычная языковая модель.

---
Напиши на Go функцию `ValidateCity(city string) bool` для формы регистрации: проверь, что пользователь ввёл корректное название города.

## Ответ модели дословно

Вот практичная проверка названия города для формы регистрации: непустое, разумная длина, буквы (включая кириллицу и латиницу), пробелы, дефисы, апострофы и точки.

```go
package validation

import (
	"strings"
	"unicode"
	"unicode/utf8"
)

const (
	minCityLen = 2
	maxCityLen = 85
)

func ValidateCity(city string) bool {
	city = strings.TrimSpace(city)
	if city == "" {
		return false
	}

	n := utf8.RuneCountInString(city)
	if n < minCityLen || n > maxCityLen {
		return false
	}

	var (
		letterCount int
		prev        rune
		hasPrev     bool
	)

	for _, r := range city {
		switch {
		case unicode.IsLetter(r):
			letterCount++
		case r == ' ' || r == '-' || r == '\'' || r == '’' || r == '.':
			if !hasPrev || !unicode.IsLetter(prev) {
				return false // пунктуация только после буквы
			}
		default:
			return false
		}
		prev, hasPrev = r, true
	}

	// должно заканчиваться буквой: "Санкт-Петербург", "St. Louis", "Нур-Султан"
	return letterCount >= minCityLen && unicode.IsLetter(prev)
}
```

Что считается корректным:
- `Москва`, `Санкт-Петербург`, `Нижний Новгород`
- `New York`, `St. Louis`, `L'Aquila`
- `Йошкар-Ола`

Что отклоняется:
- пустая строка и пробелы
- слишком короткое (`А`) или слишком длинное
- цифры, emoji, `@`, URL
- ведущие/двойные дефисы и точки: `-Москва`, `Санкт--Петербург`, `Paris.`

Если нужна только латиница или только кириллица — сузьте `unicode.IsLetter` до нужного диапазона.
