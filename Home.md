![demo.gif](demo.gif)

# TUI Compose
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
![Go Version](https://img.shields.io/github/go-mod/go-version/romanSPB15/tui-compose)
[![Go Reference](https://pkg.go.dev/badge/github.com/romanSPB15/tui-compose/v3.svg)](https://pkg.go.dev/github.com/romanSPB15/tui-compose/v3)
![Go Report Card](https://goreportcard.com/badge/github.com/romanSPB15/tui-compose)


Легковесный фреймворк для удобной разработки TUI-интерфейсов на Go с простым API, готовыми виджетами и встроенной поддержкой асинхронного обновления UI.

## Быстрый старт
```go
package main

import "github.com/romanSPB15/tui-compose/v3"

func main() {
    wnd := tui.NewWindow()
    wnd.SetTitle("Моё приложение")

    label := tui.NewStaticLabel("Привет, TUI!").ColorizeForeground(tui.Cyan)

    btn := tui.NewButton("Выход", func() {
        wnd.Quit()
    })

    box := tui.NewVBox(label, btn)
    wnd.SetContent(box)

    wnd.Run()
}
```

Этот код:
- Устанавливает окну терминала заголовок «Моё приложение»(необязательно);
- Создаёт виджеты `Label` и `Button`, и создаёт контейнер;
- Устанавливает контейнер как содержимое окна;
- И запускает рантайм tui-compose.

Чтобы нажать на кнопку, используйте `TAB` для того чтобы переключить на неё фокус, и нажмите `ENTER`.
Приложение будет закрыто. Но tui-compose поддерживает мышь, так что можно использовать и её.