# xmlstream

Reads and writes XML quickly, one thing after the other, without a tree in the memory.

- `NewReader` begins to read a document. `Next` goes to the next thing and tells what it is: an element that begins or
  ends, text, a comment, a note for a program, or the end.
- `Name`, `Local`, `Space`, `Attribute` and `Text` tell about where the reader is. `Is` compares the name of an element
  without a copy of it.
- `Inside` returns all the text in an element, and `Skip` goes past one that does not matter.
- `NewWriter` writes a document, and `NewIndented` one that people can read well. `Finish` tells whether anything could
  not be written, so no call before it needs care.
- `Take` returns what is written so far, for documents that do not fit in the memory.

Errors tell the line and the column. Documents may be in UTF-8, UTF-16 or any encoding that the package `charset`
knows.

The document type is read over. So entities of its own, such as `&company;`, are errors, and attributes that only it
tells about are missing. No other file is ever opened, and no small document can become a large one. A prefix that was
not declared is not an error: `Space` returns nothing then.

A document of 20 MB with 2.7 million parts takes about a second here. The package `xml` follows the rules and the words
of Go's `encoding/xml` instead.

## Use

```
dependency octets ^0.1.5 registry foundation
dependency xmlstream ^0.1.0 registry foundation
```

```foundation
import octets
import xmlstream

// Returns the titles in a feed.
fn titles(feed octets.Octets) Result<String, xmlstream.Error> {
    var from = xmlstream.NewReader(feed)
    var out = ""
    while true {
        const kind = from.Next() else reason {
            return .Err(reason)
        }
        match kind {
            Start: {
                if !from.Is("title") continue
                const title = from.Inside() else reason {
                    return .Err(reason)
                }
                out += title + "\n"
            }
            Finished: {
                break
            }
            _: {}
        }
    }
    .Ok(out)
}

fn feed(title String) Result<octets.Octets, String> {
    var to = xmlstream.NewIndented("  ")
    to.Declare()
    to.Start("rss")
    to.Attribute("version", "2.0")
    to.Start("channel")
    to.Element("title", title)
    to.Finish()
}
```

It was compared with the test suite of the W3C and with Expat, also on 24,000 documents with random faults. Where they
differ, it is about the document type, or about a wrong version in the declaration, which is an error here.

## License

MIT OR Apache-2.0.
