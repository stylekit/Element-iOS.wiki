## GraphicDrawing research:

- UIView is always using CoreAnimation backing instead of the three modes that NSView supports

Drawing in UIView:

```swift
override drawRect(){
	let context:CGContextRef = UIGraphicsGetCurrentContext()
}

override func drawRect(rect: CGRect) {
  var path = UIBezierPath(ovalInRect: rect)
  UIColor.greenColor().setFill()
  path.fill()
}

//Drawing a gradient:
override func drawRect(rect: CGRect) {
 
      //2 - get the current context
      let context = UIGraphicsGetCurrentContext()
      let colors = [startColor.CGColor, endColor.CGColor]
 
      //3 - set up the color space
      let colorSpace = CGColorSpaceCreateDeviceRGB()
 
      //4 - set up the color stops
      let colorLocations:[CGFloat] = [0.0, 1.0]
 
      //5 - create the gradient
      let gradient = CGGradientCreateWithColors(colorSpace, 
                                                colors, 
                                                colorLocations)
 
      //6 - draw the gradient
      var startPoint = CGPoint.zeroPoint
      var endPoint = CGPoint(x:0, y:self.bounds.height)
      CGContextDrawLinearGradient(context, 
                                  gradient, 
                                  startPoint, 
                                  endPoint, 
                                  0)
    }
}

```

some obj-c example: 

```obj-c
//Draw Lines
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
 
 Draw Rectangle
 
 //Get the CGContext from this view
 CGContextRef context = UIGraphicsGetCurrentContext();

 //Draw a rectangle
 CGContextSetFillColorWithColor(context, [UIColor redColor].CGColor);
 //Define a rectangle
 CGContextAddRect(context, CGRectMake(10.0, 150.0, 60.0, 120.0));     //X, Y, Width, Height
 //Draw it
 CGContextFillPath(context);
```

## For loop alternative for swift3 (using while):
```swift
//Continue won't work with the bellow:
var i = 0
while i < N {
  if predicate(i) break
  i += 1
}
if(i < N)
/* loop terminated early */
else
/* loop completed */
```

//enumerate:
for (index, value) in shoppingList.enumerate() {
    print("Item \(index + 1): \(value)")
}

//repeat while:

```swift
var size = 10
repeat {
    // Increment.
    size++

    // Print the value.
    print(size)
} while size < 16
```

## Map, filter, reduce (there is also other higher-functions like: flatMap)
**map**: Map is the function we just saw, which allows you to to operate over the elements of a collection and then return a new array with the results.

**filter**: The filter function will take a function that returns a boolean. You will decide what objects should be part of the new array and which ones won’t. For example, if you have an array of numbers that go from 1 to 200 sequentially, you can filter the array to return a new one that contains only even numbers.

**reduce**: The reduce function will collapse a collection into something else. For example, suppose you have an array of numbers, and you wanted to add them up and return that result. You could achieve this using the reduce function..