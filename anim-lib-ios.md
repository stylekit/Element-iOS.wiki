### Notes on anim lib for ios:

- based on AnimLib for macOS

```swift
/**
 * Idea for Animator closure (curried closure?)
 * Interruptible/Interactive 60FPS animation
 */
let rect = addSubView(CGRect(50,50).fill(.green).draw())//adds a green rect to view via GraphicsLib 👌
Animator(from:0,to:100,duration:0.5,easing:.easeOut){ val in 
	let color:NSColor = .blue.interpolate(.red,val/100)
	rect.fill = Fill(color)
	rect.draw()//draws a new color
	rect.x = val//moves the view
}
```