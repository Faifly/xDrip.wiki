# Code style

Please follow LinkedIn's Swift style guide:
[https://github.com/linkedin/swift-style-guide](https://github.com/linkedin/swift-style-guide)

A couple of additions:
* In closures don't directly use weak reference to `self`, use this pattern instead:
```
guard let self = self else { return }
```