# url

Web addresses for [Freki](https://github.com/carenaudo/freki-index): build them safely from any text, take them apart, and follow
links. It needs no effects.

```
freki add url
```

```freki
use net
use url

fn item(name: string) -> Result<string, string> uses net {
    // A name such as `a/b?c` stays one part, and an empty one is an `Err`.
    let address = url.join("https://api.example.com/items", [name])?
    net.get(url.with_field(address, "lang", "es"))
}

test "asks for the item" {
    net.fake("https://api.example.com/items/a%2Fb%3Fc?lang=es", "found")
    assert(item("a/b?c") == Ok("found"))
}
```

`freki doc url` lists everything.

MIT license.
