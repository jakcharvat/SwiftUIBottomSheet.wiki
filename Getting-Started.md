I haven't been able to figure out how to package this thing as a Swift Package (yet!), so for now if you want to use this package you'll have to add it to your project yourself. Clone or download this repo, then copy the contents of the `src` folder to your project.

Next, all you have to do to make the sheet appear on your screen is using one of the [initializers](https://github.com/jakcharvat/SwiftUIBottomSheet/wiki/Initializers) of the `BottomSheet` struct and passing it to SwiftUI's `overlay(_:)` modifier on the view you'd like to display the sheet over:

```swift
struct ContentView: View {
    var body: some View {
        MyMainView()
            .overlay(
                // Bottom Sheet initializer goes here
                ...
            )
    }
}
```