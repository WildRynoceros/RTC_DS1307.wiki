## About
This is my library for the DS1307 real time clock. I made this library for an LED clock I wanted to make, as well as because some of the other libraries for this module were not as fully featured as I hoped. It's a work in progress, but as of the writing of this wiki (1/22/2018), it's functional.

Read the DS1307's datasheet and documentation [here](https://datasheets.maximintegrated.com/en/ds/DS1307.pdf).

## Limitations
Note that the DS1307 was designed to be used from 2000 through 2099, internally handling all leap years. As such, the RTC_Time class has been designed to around the DS1307's idea of time to prevent setting the DS1307 into undefined operation. It is possible to use it for timekeeping for other years, but this will require some rewriting in the RTC_Time class to prevent its self-correction.