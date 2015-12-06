# Envlogger

## Short Description
Read temperature, barometric pressure and humidity from the raspberry pi sense hat and log the results in a text file

## What does it do?
Envlogger reads environment variables (temperature, barometric pressure and humidity) in real time from the raspberry pi sense hat and records the results in a log file. As the sampling process progresses, the program will provide feedback using the sense hat 8x8 led display

The program will give the user control over the sampling frequency and number of samples. 

Also, a program to analyze the log files is included as part of this project.

## What do you need?
* Raspberry pi
* sense hat (more info: https://www.raspberrypi.org/learning/getting-started-with-the-sense-hat/)

## Included files:
* **envlogger.py**: "interactive" version of the logging program
* **envlogger_a.py**: "standalone" version of the logging program
* **logread.py**: program to analyze envlogger log files
* **sensefile.dat**: sample data file (optional)
* **sensefile1.dat**: sample data file (60 samples taken every 60 seconds)

