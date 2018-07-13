```go
import (
	"fmt"
	"log"
	"net"

	"github.com/cenkalti/rpc2"
)

type Args struct{ A, B int }
type Reply int

func main() {
	srv := rpc2.NewServer()
	srv.Handle("add", func(client *rpc2.Client, args *Args, reply *Reply) error {

		// Access client address
		remoteAddr, _ := client.State.Get("RemoteAddr")
		fmt.Println("client address:", remoteAddr.(net.Addr))

		// Reversed call (server to client)
		var rep Reply
		client.Call("mult", Args{2, 3}, &rep)
		fmt.Println("mult result:", rep)

		*reply = Reply(args.A + args.B)
		return nil
	})

	lis, _ := net.Listen("tcp", "127.0.0.1:5000")
	for {
		conn, err := lis.Accept()
		if err != nil {
			log.Fatal("rpc.Serve: accept:", err.Error())
		}
		codec := rpc2.NewGobCodec(conn)
		state := rpc2.NewState()
		state.Set("RemoteAddr", conn.RemoteAddr())
		go srv.ServeCodecWithState(codec, state)
	}
}
```