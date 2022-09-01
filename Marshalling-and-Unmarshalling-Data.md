Technically speaking, there is no (un)marshal step when transmitting Cap'n Proto structs over the wire.  The Go types you compiled in the previous step are wrappers around a `[]byte` buffer, whose getters and setters operate on specific offsets.  To send these types over the wire, you need only send the underlying buffer.

In this sense, operations like `Marshal` and `Unmarshal` are misnomers.  Nevertheless, we use this terminology for three reasons:

1. it is familiar to most Go developers,
2. it conveys the pattern for effective use (unmarshal bytes into structs; marshal structs into bytes)
3. it provides an obvious place for hooking in Cap'n Proto's [packed encoding](https://capnproto.org/encoding.html#packing).

In the present section, we will show you how to obtain a `[]byte` buffer from your Cap'n Proto types that can be written to a file or network socket, and we will show you how to perform the reverse operation:  transforming a `[]byte` buffer into one of your Cap'n Proto types.  Lastly, we will show you how you can use the `Encoder` and `Decoder` types to stream capnp messages over any `io.Writer` or `io.Reader`, respectively.

## Marshalling and Unmarshalling

// TODO

## Streaming

```go
package main

import (
    "os"

    "foo/books"
    "capnproto.org/go/capnp/v3"
)

func main() {
    // Make a brand new empty message.  A Message allocates Cap'n Proto structs.
    msg, seg, err := capnp.NewMessage(capnp.SingleSegment(nil))
    if err != nil {
        panic(err)
    }

    // Create a new Book struct.  Every message must have a root struct.
    book, err := books.NewRootBook(seg)
    if err != nil {
        panic(err)
    }
    book.SetTitle("War and Peace")
    book.SetPageCount(1440)

    // Write the message to stdout.
    err = capnp.NewEncoder(os.Stdout).Encode(msg)
    if err != nil {
        panic(err)
    }
}
```

These datatypes can also be read from byte-streams, as follows:

```go
package main

import (
    "fmt"
    "os"

    "foo/books"
    "capnproto.org/go/capnp/v3"
)

func main() {
    // Read the message from stdin.
    msg, err := capnp.NewDecoder(os.Stdin).Decode()
    if err != nil {
        panic(err)
    }

    // Extract the root struct from the message.
    book, err := books.ReadRootBook(msg)
    if err != nil {
        panic(err)
    }

    // Access fields from the struct.
    title, err := book.Title()
    if err != nil {
        panic(err)
    }
    pageCount := book.PageCount()
    fmt.Printf("%q has %d pages\n", title, pageCount)
}
```

In addition, each type has a `.Message()` method that returns a [`capnp.Message`](https://pkg.go.dev/capnproto.org/go/capnp/v3#Message), which can be directly marshaled into `[]byte`s using [`Message.Marshal`](https://pkg.go.dev/capnproto.org/go/capnp/v3#Message.Marshal), and unmarshaled with a corresponding call to [`Message.Unmarshal`](https://pkg.go.dev/capnproto.org/go/capnp/v3#Message.Unmarshal).

Lastly, [packed encodings](https://capnproto.org/encoding.html#Packing) are supported via the following methods:

- [`NewPackedEncoder`](https://pkg.go.dev/capnproto.org/go/capnp/v3#NewPackedEncoder)
- [`NewPackedDecoder`](https://pkg.go.dev/capnproto.org/go/capnp/v3#NewPackedDecoder)
- [`MarshalPacked`](https://pkg.go.dev/capnproto.org/go/capnp/v3#MarshalPacked)
- [`UnmarshalPacked`](https://pkg.go.dev/capnproto.org/go/capnp/v3#UnmarshalPacked)
