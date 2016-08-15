Welcome to the Element-iOS wiki!


- UIView is always using CoreAnimation backing instead of the three modes that NSView supports

Drawing in UIView:

```swift
override drawRect(){
	let context:CGContextRef = UIGraphicsGetCurrentContext()
}

```

some obj-c example: 

```obj-c

(void) drawRect:(CGRect)rect{
	 //Get the CGContext from this view
	 CGContextRef context = UIGraphicsGetCurrentContext();

	 //Set the stroke (pen) color
	 CGContextSetStrokeColorWithColor(context, [UIColor blueColor].CGColor);
	 //Set the width of the pen mark
	 CGContextSetLineWidth(context, 5.0);

	 // Draw a line
	 //Start at this point
	 CGContextMoveToPoint(context, 10.0, 30.0);

	 //Give instructions to the CGContext
	 //(move "pen" around the screen)
	 CGContextAddLineToPoint(context, 310.0, 30.0);
	 CGContextAddLineToPoint(context, 310.0, 90.0);
	 CGContextAddLineToPoint(context, 10.0, 90.0);

	 //Draw it
	 CGContextStrokePath(context);
 }
```