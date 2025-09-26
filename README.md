import RPi.GPIO as GPIO
import time

# Use BCM pin numbering
GPIO.setmode(GPIO.BCM)

# Set GPIO pin 17 as output
LED_PIN = 17
GPIO.setup(LED_PIN, GPIO.OUT)

print("LED blinking... Press CTRL+C to stop")

try:
    while True:
        GPIO.output(LED_PIN, GPIO.HIGH)  # LED ON
        time.sleep(1)                   # Wait 1 second
        GPIO.output(LED_PIN, GPIO.LOW)   # LED OFF
        time.sleep(1)                   # Wait 1 second

except KeyboardInterrupt:
    print("Exiting...")

finally:
    GPIO.cleanup()  # Reset GPIO pins
