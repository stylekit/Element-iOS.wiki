Welcome to the Element-iOS wiki!


- UIView is always using CoreAnimation backing instead of the three modes that NSView supports

Drawing in UIView:

```swift
override drawRect(){
	let context = UIGraphicsGetCurrentContext()
}

```