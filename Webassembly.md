
# Using gopcua in the browser

`Makefile`

```make
.PHONY: wasm
wasm:
	GOARCH=wasm GOOS=js go build -o lib.wasm main.go
```

`main.go`

```go
package main

import (
	"fmt"
	"log"
	"syscall/js"

	"github.com/wmnsk/gopcua/datatypes"
)

func decode(args []js.Value) {
	data := args[0]
	// convert incoming values into byte slice
	b := make([]byte, data.Length())
	for index := 0; index < data.Length(); index++ {
		b[index] = byte(data.Index(index).Int())
	}
	// decode byte slice
	s, err := datatypes.DecodeFloat(b)
	if err != nil {
		log.Println(err)
	}
	log.Println(s.Value)
}

func main() {
	c := make(chan struct{}, 0)

	fmt.Println("hello world")

	js.Global().Set("decode", js.NewCallback(decode))
	<-c
}
```

`index.html`

```html
<!doctype html>
<html>

  <head>
    <meta charset="utf-8">
    <title>Go wasm</title>
  </head>

  <body>
    <script src="wasm_exec.js"></script>
    <script>
      const go = new Go()

      const awesome = () => {
        const data = [0x64, 0x06, 0xa0, 0x40]
        decode(data)
      }

      WebAssembly.instantiateStreaming(fetch("lib.wasm"), go.importObject).then(async result => {
        await go.run(result.instance)
      }).catch((err) => {
        console.error(err)
      })

    </script>
    <button onClick="awesome()" id="addButton">Add</button>
  </body>

</html>
```

`server.go`

```go
package main

import (
	"flag"
	"log"
	"net/http"
)

var (
	listen = flag.String("listen", ":7070", "listen address")
	dir    = flag.String("dir", ".", "directory to serve")
)

func main() {
	flag.Parse()
	log.Printf("listening on %q...", *listen)
	log.Fatal(http.ListenAndServe(*listen, http.FileServer(http.Dir(*dir))))
}
```
