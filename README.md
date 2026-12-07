# Fully Autonomous RC Car

I built an autonomous RC car that uses an ultrasonic sensor to detect obstacles and decide where to go. The sensor is mounted on a servo motor, so the car can check the distance in different directions.

I designed the PCB, programmed the AVR microcontroller in C, and assembled the car.

## How It Works

1. The car moves forward while the path is clear.
2. When it detects an obstacle, it stops.
3. The servo turns the ultrasonic sensor right and left to measure the distance on each side.
4. The car turns toward the side with more space.
5. If both sides are blocked, the buzzer sounds and the car turns around.
6. The process repeats.

## Hardware

- AVR microcontroller
- Custom-designed PCB
- Ultrasonic sensor
- Servo motor
- Motor driver
- RC car chassis and DC motors
- Buzzer
- LCD
- Battery

## Software

The firmware is written in AVR C. I used separate drivers for GPIO, timers, interrupts, PWM, and the LCD.

The ultrasonic sensor uses timer and external interrupt callbacks to measure the echo pulse. The servo is controlled with PWM, and the motor direction is controlled through four output pins.

## Demo Video

https://youtu.be/VBj9RqkMqNg?si=wWDf1tBFDqzWFoyj

## Author

Abd El Rahman Sidky
