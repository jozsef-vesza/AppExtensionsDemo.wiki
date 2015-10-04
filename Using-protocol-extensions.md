## Introduction 🙋

Protocol extensions have been available in Swift since 2.0, and they have become very popular among the developer community. This new feature allows you to define default implementation for protocols. This way, you can define the behavior of all instances conforming to a protocol.

## Case study: This project 👓

The development for this project started when Swift 2 was still in beta. The focus of my efforts was to learn how extensions work, so I didn't dive head-first into the new language features at the time. But now that Swift 2 is out, I took some time to revisit a few old decisions in the project. 

### The past 👴

There is one particular area where code duplication was really obvious. The app extension uses view models to toggle the switch between Done/Todo items. When the user switches the segmented control, an instance of `DoneViewModel` or `NotDoneViewModel` gets created, and populates the table view.

![](http://i.imgur.com/GtmXtPV.gif)

The implementation for these types is almost identical. Here is the old version of:
* [NotDoneViewModel](https://github.com/jozsef-vesza/AppExtensionsDemo/blob/2958315d78fdf9c675ee527f7b08a3bcfc817136/SegmentedToday/View%20Models/NotDoneViewModel.swift)
* [DoneViewModel](https://github.com/jozsef-vesza/AppExtensionsDemo/blob/2958315d78fdf9c675ee527f7b08a3bcfc817136/SegmentedToday/View%20Models/DoneViewModel.swift)

It's easy to spot the problem here. The only difference between these two types is which items they display:

```swift
var items: [ShoppingItem] {
    return store.items().filter { $0.status != false }
}
```

Time for some protocol extension!

### The upgrade 💪

Let's take a deeper look at the view model type:
* Common behavior: they both interact with the data store the same way.
* Unique behavior: they differ in filtering the data coming from the store.

The goal is clear: we want to provide a shared implementation for the common behavior. Both view models retrieve items from a data store. To encapsulate these properties, let's define a new protocol:

```swift
public protocol DataProviderType {
    var items: [ShoppingItem] { get }
    var store: ShoppingStoreType { get }
}
```

Our goal is the following: If a view model is known to interact with a data store, we want to define, how that interaction. To summarize: we want to provide default implementation for `TodoViewModelType`s  which are also `DataProviderType`s. Add the following extension to `TodoViewModelType`:

```swift
public extension TodoViewModelType where Self: DataProviderType {
    
    func count() -> Int {
        return items.count
    }
    
    func titleForRow(row: Int) -> String {
        return items[row].name
    }
    
    func statusForRow(row: Int) -> Bool {
        return items[row].status
    }
    
    func toggleStatusForRow(row: Int) {
        store.toggleItem(items[row])
    }
    
    func addItemWithTitle(title: String) {
        store.addNewItemWithTitle(title)
    }
    
    func clearAllDone() {
        store.clearAllDone()
    }
}
```

Now all that's left for us to do is to update the definition of our view model types, and remove the code for the shared implementation.

```swift
struct DoneViewModel: TodoViewModelType, DataProviderType {
    
    let store: ShoppingStoreType
    
    var items: [ShoppingItem] {
        return store.items().filter { $0.status != false }
    }
    
    init(store: ShoppingStoreType = ShoppingItemStore()) {
        self.store = store
    }
    
    func dataForRow(row: Int) -> TodoCellDataType {
        return TodayCellData(title: titleForRow(row), checked: statusForRow(row))
    }
}
```

Take a look at the final implementations:
* [NotDoneViewModel](https://github.com/jozsef-vesza/AppExtensionsDemo/blob/master/SegmentedToday/View%20Models/NotDoneViewModel.swift)
* [DoneViewModel](https://github.com/jozsef-vesza/AppExtensionsDemo/blob/master/SegmentedToday/View%20Models/DoneViewModel.swift)

## Conclusion 🏁

It's easy to see how protocol extensions can improve our code, but the technique does require a shift in your thought process. I recommend starting with smaller methods, which can be isolated easily.

## Resources 🍰

* [Protocol-Oriented Programming in Swift](https://developer.apple.com/videos/play/wwdc2015-408/): The definitive starting point for protocol extensions.
* [Apple's Swift book on protocol extensions](https://developer.apple.com/library/ios/documentation/Swift/Conceptual/Swift_Programming_Language/Protocols.html#//apple_ref/doc/uid/TP40014097-CH25-ID521): The official docs
* [Introducing Protocol-Oriented Programming in Swift 2](http://www.raywenderlich.com/109156/introducing-protocol-oriented-programming-in-swift-2): A great tutorial to help you get familiar with the technique.