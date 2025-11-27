# turtle code
car code
import turtle

t = turtle.Turtle()
t.speed(3)

# Body
t.color("blue")
t.begin_fill()
t.forward(200)
t.left(90)
t.forward(40)
t.left(90)
t.forward(200)
t.left(90)
t.forward(40)
t.left(90)
t.end_fill()

# Top part
t.begin_fill()
t.forward(50)
t.left(90)
t.forward(50)
t.right(90)
t.forward(100)
t.right(90)
t.forward(50)
t.left(90)
t.forward(50)
t.end_fill()

# Wheels
t.up()
t.goto(50, -20)
t.down()
t.color("black")
t.begin_fill()
t.circle(20)
t.end_fill()

t.up()
t.goto(150, -20)
t.down()
t.begin_fill()
t.circle(20)
t.end_fill()

t.hideturtle()
turtle.done()
