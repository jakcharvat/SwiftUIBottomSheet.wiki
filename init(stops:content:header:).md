This initializer creates an instance of the `BottomSheet` struct with the given stops, content and header view.

Use this initializer if you don't want to leave calculating the stop positions up to the `BottomSheet` and rather want to provide point-based values yourself. The stops represent the content heights the sheet should snap to and are specified in points from the top of the main content (excluding the title).

[`init(_:stops:content:)`](#initStopsContent) is a simpler version of this initializer if you don't need a custom header and can afford to simply pass a title string to `BottomSheet` to be used for the header.

#### Signature:

```swift
init(stops: [CGFloat], content: () -> MainContent, header: () -> HeaderContent)
```

#### Params:

- **stops**: The content heights the sheet should snap to and are specified in points from the top of the main content (excluding the title)
- **content**: The main content of the sheet
- **header**: The view to be displayed in the header section of the sheet

#### Example:

```swift
BottomSheet(stops: [10, 20]) {
    Text("This is the content of the sheet")
        .frame(width: 100, height: 100)
} header: {
  	Text("This is my custom header")
  			.font(.largeTitle)
  			.fontWeight(.black)
}
```