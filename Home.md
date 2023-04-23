# Quin AI Android SDK

![image (1)](https://user-images.githubusercontent.com/112876992/222405013-487c28f7-5bfc-4265-8f0c-1b8a890101f7.png)

***

1. What is Quin AI ?

Quin AI is a real-time digital customer analytics tool that helps e-commerce websites predict visitors' behavior after only 3-clicks, and engage them in real-time.

2. What is Quin AI iOS SDK ?

Quin AI iOS SDK is used to create and send events to the Quin AI backend. In result of tracked events, you will get actions.

***

## SETUP



First import the library by following lines.

```swift
import "github.com/quinai/ios-sdk"
```

In order to initialize sdk first set configs with the following line.

```swift
Quin.sharedInstance.setConfig(apiKey: "api-key", domain: "domain")
 ```

Then set user with the following line.

```swift
Quin.sharedInstance.setUser(googleClientId: "client-id") 
```

***

## Sending Events

In order to send events there are several defined functions. Creating custom events and sending them is also possible.

### Creating Predefined events

In Quin AI we have a set of predefined events that require minimum set of data for the backend.
Following predefined functions are the functions that returns predefined events by Quin AI SDK.

```swift
pageViewHomeEvent()
pageViewListingEvent(label:String)
addToCartListingEvent(item: Item, quantity: Int)
filterEvent()
pageViewDetailEvent(item: Item)
addToCartDetailEvent(item: Item, quantity: Int)
addToFavouritesEvent(item: Item)
productInfoEvent(item: Item)
deliveryInfoEvent(item: Item)    
commentsEvent()
quantityDetailEvent(item: Item, quantity: Int)
quantityCartEvent(item: Item, quantity: Int)
goToCartEvent()
continueShoppingEvent()
removeFromCartEvent(item: Item, quantity: Int)
emptyCartEvent()
checkoutEvent()
loginEvent()
discountCodeEvent(discountCode: String)
deliveryFeeEvent()
adressEvent()
paymentTypeEvent()
purchaseCompletedEvent(totalBasketSize: Int)
addToCartServiceEvent()
```

In order to use those functions simply call the functions of Event as examples shown below.

* Returns Event structure with filled with home pageview data.
```swift
Event.pageViewHomeEvent()
```

* Takes item as Item struct and quantity as integer. Returns Event structure filled with add to cart, item, and quantity data.
> Item can be nil.
```swift
Event.addToCartListingEvent(item: <Item>, quantity: 2)
```

### Sending Predefined events

Sending those events can be done by calling predefined functions. All of predefined function are shown in below.

```swift
sendPageViewHomeEvent(completion:@escaping ActionHandler)
sendPageViewListingEvent(label:String, completion:@escaping ActionHandler)
sendAddToCartListingEvent(item:Item, quantity: Int, completion:@escaping ActionHandler)
sendFilterEvent(completion:@escaping ActionHandler)
sendPageViewDetailEvent(item:Item, completion:@escaping ActionHandler)
sendAddToCartDetailEvent(item:Item, quantity: Int, completion:@escaping ActionHandler)
sendAddToFavouritesEvent(item:Item, completion:@escaping ActionHandler)
sendProductInfoEvent(item:Item, completion:@escaping ActionHandler)
sendCommentsEvent(completion:@escaping ActionHandler)
sendQuantityDetailEvent(item:Item, quantity: Int, completion:@escaping ActionHandler)
sendQuantityCartEvent(item:Item, quantity: Int, completion:@escaping ActionHandler)
sendGoToCartEvent(completion:@escaping ActionHandler)
sendContinueShoppingEvent(completion:@escaping ActionHandler)
sendRemoveFromCartEvent(item:Item, quantity: Int, completion:@escaping ActionHandler)
sendEmptyCartEvent(completion:@escaping ActionHandler)
sendCheckoutEvent(completion:@escaping ActionHandler)
sendLoginEvent(completion:@escaping ActionHandler)
sendDiscountCodeEvent(discountCode:String, completion:@escaping ActionHandler)
sendDeliveryFeeEvent(completion:@escaping ActionHandler)
sendAdressEvent(completion:@escaping ActionHandler)
sendPaymentTypeEvent(completion:@escaping ActionHandler)
sendPurchaseCompletedEvent(totalBasketSize:Int, completion:@escaping ActionHandler)
sendAddToCartServiceEvent(item:Item, quantity: Int, completion:@escaping ActionHandler)
```

Above functions can be used from Quin.shared instance, as shown in below.

* Sends event of pageview at homepage.
```swift
Quin.sharedInstance.sendPageViewHomeEvent()
```

* Sends event of adding to basket at listing page. Takes item as Item struct and quantity as integer.
> Item can be nil.
```swift
Quin.sharedInstance.sendAddToCartListingEvent(item: <Item>, quantity: 2)
```

Above send funtions makes a callback as type ActionHandler which is (Action) -> void.

### Custom events

There is an event structure for the ones thoose want to create their own events. Custom events can be created as follows.
> Item can be nil.

```swift
let event = Event(category: "\(EventCategory.detail)",
 action: "\(EventAction.click)",
 label: "\(EventLabel.productinfo)",
 url: "https://github.com",
 customAttributes: ["quantity":"2"],
 item: <Item>)
```

In order to send those events, track function can be used as shown in example below.

```swift
Quin.sharedInstance.track(event: event)
```

Above track funtion makes a callback as type ActionHandler which is (Action) -> void.

***

## Structures

### Item
The item structure holds the information about the item such as name, category, price etc.

```swift
Item {
 id: String,
 name: String,
 category: String,
 price: Decimal,
 currency: String,
 customAttributes: Dictionary<String, String>
}
```

Here is an example of Item creation.

```swift
Item(id: "1250353863",
 name: "wooden chair",
 category: "Garden",
 price: 39.99,
 currency: "USD",
 customAttributes: ["tag", "yellow"])
```

### Action
Action is the structure that tracker or send functions returns. Action holds the properties such as category, promotion code, display etc.
Resulted action which has the following structure can be used to show pop-ups on the screen.

```swift
Action {
   actionId: String
   actionType: String
   category: String
   promotionCode: String
   custom: Bool
   display: Display
   html : String
}
```

### Display
Display structure holds the actions display properties that is required to draw the pop-up.

```swift
Display {
    paddle: Bool
    position: String
    fields: Dictionary<String,DisplayField>
    properties: Dictionary<String,DisplayProperty>
}
```

### DisplayField
DisplayField structure holds the field entity of an display object.

```swift
DisplayField {
    name: String
    text: String
    color: String
    url: String
    position: String
}
```

### DisplayProperty
DisplayProperty structure holds the property entity of an display object.

```swift
DisplayProperty {
    propertyType: String
    label: String
    placeholder: String
    required: String
    options: Array<String>
}
```

Here is an example of returned structure Action.

```swift
Action: {
    actionId:      "d3da1e3c5b1f8159",
    actionType:    "upsell",
    category:      "Garden > Storage > Storage Wardrobe",
    promotionCode: "QTK1-4RSS-RR38-FTGR",
    custom:        false,
    display: {
        paddle:   true,
	position: "center",
        fields: {
            "actionButton": {
		Name:     "actionButton",
		Text:     "Copy",
		Color:    "#f59f1d",
		Url:      "",
		Position: "",
	    },
            "dismissButton": {
		Name:     "dismissButton",
		Text:     "Close",
		Color:    "#ffffff",
		Url:      "",
		Position: "",
	    },
	    "image": {
		Name:     "image",
		Text:     "",
		Color:    "",
		Url:      "https://cdn.thequin.ai/act/20221221-efab69f589f50a1a62ae5d4a2c785e29.png",
		Position: "top",
	    },
            "background": {
		Name:     "background",
		Text:     "",
		Color:    "#ffe8b3",
		Url:      "",
		Position: "",
	    },
            "description": {
		Name:     "description",
		Text:     "Don't forget to use your %10 discount code. You can get a maximum discount of $100",
		Color:    "#000000",
		Url:      "",
		Position: "",
	    }
        },
    properties: nil
    }
}
```

***


## Troubleshooting

For any problems or further questions you can contact us with from hello@quinengine.com address.  

