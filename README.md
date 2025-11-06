# TEC-284-PracticeExamtry
Turn on LEDs with push button
from gpiozero import Button, LED
from time import sleep

#Define the GPIO pins for the RGB LED
red_led = LED(17) # GPIO pin for the red LED
green_led = LED(27) # GPIO pin for the green LED
blue_led = LED(22) # GPIO pin for the blue LED

#Define the GPIO pins for the buttons
button_red = Button(5) # GPIO pin for the red button
button_green = Button(6) # GPIO pin for the green button
button_blue = Button(13) # GPIO pin for the blue button

#Define functions to turn the LEDs on
def turn_on_red():
print("Red LED ON")
red_led.on()

def turn_on_green():
print("Green LED ON")
green_led.on()

def turn_on_blue():
print("Blue LED ON")
blue_led.on()

#Define functions to turn the LEDs off
def turn_off_red():
print("Red LED OFF")
red_led.off()

def turn_off_green():
print("Green LED OFF")
green_led.off()

def turn_off_blue():
print("Blue LED OFF")
blue_led.off()

#Attach button presses to LED control
button_red.when_pressed = turn_on_red
button_red.when_released = turn_off_red

button_green.when_pressed = turn_on_green
button_green.when_released = turn_off_green

button_blue.when_pressed = turn_on_blue
button_blue.when_released = turn_off_blue

#keep the program running
try:
while True:
sleep(0.1) # Small delay to prevent high CPU usage
except KeyboardInterrupt:
print("Exiting program")
