### Notes on anim lib for ios:

- based on AnimLib for macOS

```swift
/**
 * Idea for Animator closure (curried closure?)
 * NOTE: This syntax creates a rect and animates it in just 2 lines of code 😍😍😍
 * Interruptible/Interactive 60FPS animation
 */
let rect = addSubView(CGRect(50,50).fill(.blue).draw())//adds a green rect to view via GraphicsLib 👌
Animator(from:0,to:100,duration:0.5,easing:.easeOut){ val in 
	let color:NSColor = .blue.interpolate(.red,val/100)
	rect.fill = Fill(color)
	rect.draw()//draws a new color
	rect.x = val//moves the view
}.start()/*call start directly or assign to a variable for later execution*/
```

- You also have LoopAnimator, Mover, Friction, Elastic etc. (Elastic is a RubberBand like spring solver)

- You also have all the easing equations from Robert Penner. .easeOut, sineEaseOut, bounceBack etc etc.

- `.onComplete .onFrame .onStop .onStart` 