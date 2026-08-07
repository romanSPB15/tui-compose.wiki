Для того чтобы изменить виджет из внешней горутины, нужно использовать `Window.Do[AndWait]`:
```go
package main

import (
	"fmt"
	"github.com/romanSPB15/tui-compose/v3"
	"time"
)

func main() {
	wnd := tui.NewWindow()

	count := tui.NewDynamicLabel("0", 10)

	go func() {
		i := 1
		for {
			select {
			case <-wnd.OnQuit(): // Ctrl+C или wnd.Quit()
				return
			case <-time.Tick(time.Second):
				wnd.Do(func() {
					count.SetText(fmt.Sprint(i))
					i++
				})
			}
		}
	}()

	wnd.SetContent(count)
	wnd.Run()
}
```
> [!NOTE]
> `Do` vs `DoAndWait`<br>
>
> `DoAndWait` отправляет задачу в очередь, и ждёт завершения. А `Do` нет.

## События
Обработчики событий (нажатия кнопок, ввод текста и т.п.) всегда вызываются в UI-потоке, поэтому внутри них можно безопасно менять виджеты без дополнительной обёртки.
```go
package main

import (
	"github.com/romanSPB15/tui-compose/v3"
)

func main() {
	wnd := tui.NewWindow()

    field := tui.NewInputField(20)

	entered := tui.NewDynamicLabel("", 10).WithStyle(tui.FrRed)

    field.OnEnter = entered.SetText // SetText имеет сигнатуру func(string), как и OnEnter

	box := tui.NewVBox(field, entered)

	wnd.SetContent(box)
	wnd.Run()
}
```