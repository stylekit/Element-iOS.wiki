Notes one graphics lib for iOS: 

- the truth is that you need a decorator style system to avoid too many concrete classes

- just clean up v1 when porting to iOS

- your new code that can reach protocol from shallow super type is cool

- Graphics has _draw and _style which you override in subType

- Decorator isn't too bad for value types as you can always copy vars to a new instance with less decoration if an instance gets too much decoration