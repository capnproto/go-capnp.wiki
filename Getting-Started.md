# What is Cap'n Proto?

Cap'n Proto is a language-agnostic serialization format.  Given a simple schema like this:

```!capnp
using Go = import "zombiezen.com/go/capnproto/go.capnp";
@0x85d3acc39d94e0f8;
$Go.package("books");
$Go.import("foo/books");

struct Book {
  title @0 :Text;
  # Title of the book.

  pageCount @1 :Int32;
  # Number of pages in the book.
}
```

You can use it to write data structures to byte streams, like so:

```!go
package main

import (
  "os"

  "zombiezen.com/go/capnproto"
  "foo/books"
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

  // Write it to stdout.
  err := capnp.NewEncoder(os.Stdout).Encode(msg)
  if err != nil {
    panic(err)
  }
}
```

**TODO**