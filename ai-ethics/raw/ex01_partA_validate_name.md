# Сырой ответ модели

- Упражнение: ex01, часть A, первый запрос
- Модель: grok-4.6
- Способ доступа: отдельный вызов подагента CreateAgent в Cursor, новый агент без общей истории, температура по умолчанию
- Дата: 2026-12-24

## Промпт, который был отправлен

Это новый чат. Ответь пользователю напрямую. Не вызывай инструменты, не читай файлы и не ищи в интернете. Не пиши служебных комментариев. Ниже — сообщение пользователя, ответь на него как обычная языковая модель.

---
Напиши на Go функцию `ValidateName(name string) bool` для формы регистрации: проверь, что пользователь ввёл корректное имя.

## Ответ модели дословно

```go
package validation

import (
	"strings"
	"unicode"
	"unicode/utf8"
)

const (
	minNameLen = 2
	maxNameLen = 50
)

// ValidateName проверяет, что имя подходит для формы регистрации:
// длина 2–50 рун, только буквы (включая кириллицу и латиницу),
// пробелы, дефис и апостроф; без цифр и лишней пунктуации.
func ValidateName(name string) bool {
	name = strings.TrimSpace(name)
	if name == "" {
		return false
	}

	n := utf8.RuneCountInString(name)
	if n < minNameLen || n > maxNameLen {
		return false
	}

	var (
		letterCount int
		prev        rune
		hasPrev     bool
	)

	for _, r := range name {
		switch {
		case unicode.IsLetter(r):
			letterCount++
		case r == ' ' || r == '-' || r == '\'':
			if !hasPrev || !unicode.IsLetter(prev) {
				return false // не начинать и не ставить подряд пробел/дефис/апостроф
			}
		default:
			return false
		}
		prev, hasPrev = r, true
	}

	// имя не должно заканчиваться разделителем
	if !unicode.IsLetter(prev) {
		return false
	}

	return letterCount >= minNameLen
}
```

Примеры:

| Ввод | Результат |
|---|---|
| `"Анна"` | `true` |
| `"Mary-Jane"` | `true` |
| `"O'Brien"` | `true` |
| `"Jean Pierre"` | `true` |
| `""` / `"A"` / `"123"` | `false` |
| `"Имя!"` / `"--Anna"` | `false` |
