## Description
This class holds times to/from the DS1307. It is designed around the DS1307's timekeeping abilities, in order to maintain consistency and prevent undefined behavior. Seconds and minutes are allowed to be in the range of 0 to 59. This class maintains keeping hours in 24H format, so, hours are allowed to be in the range of 0 to 23. The day of the week is allowed to be in the range of 1 to 7, and by default, the class maintains 1 as Sunday. The date is allowed to be in the range of 1 to 31, though the upper limit is dependent on the month (and in the case of leap years, the year). The month is allowed to be in the range of 1 to 12. The year is allowed to be in the range of 2000 to 2099 (though, it's possible to use this for dates outside this range, so long as you're careful if you're using this with a DS1307, and you rewrite this class).  

## Methods
### `RTC_Time()`
This creates a default RTC_Time instance, set to Saturday (7) January 1, 2000, 00:00:00.
### `RTC_Time(uint16_t year, uint8_t month, uint8_t day, uint8_t hour, uint8_t min, uint8_t sec)`
This creates an RTC_Time instance based on the parameters entered. This uses the set methods listed below for all the arguments. However, it will determine the day of the week based on the date for you, based on the 1 = Sunday convention.
### `RTC_Time(uint16_t year, uint8_t month, uint8_t day, uint8_t dow, uint8_t hour, uint8_t min, uint8_t sec)`
This creates an RTC_Time instance based on the parameters entered. This uses the set methods listed. This constructor allows you to create an RTC_Time instance where you define the day of the week instead of letting the class handle it for you, if you use some other standard.
### `RTC_Time(char* date, char* time)`
This is meant to be used with the Arduino compiler's `__DATE__` and `__TIME__` defined strings. In other words, it'll create an RTC_Time instance based on the program's time of compilation.
### `setYear(uint16_t y)`
This sets the year of the RTC_Time instance. If the year entered is outside the range of 2000 to 2100, it defaults to set the year to 2000.
### `setMonth(uint8_t m)`
This sets the month of the RTC_Time instance. If the month entered is outside the range of January (1) to December (12), it'll default to January. If the date set for the time instance falls outside the range of the dates in the month set, it'll automatically set the date to the new maximum date. For example, if your RTC_Time instance was originally set to 12/31/2004, but you call `setMonth(2)`, the RTC_Time instance would become 2/29/2004 after the call.
### `setDay(uint8_t d)`
This sets the date of the RTC_Time instance. If the date entered is outside the range of 1 to however many dates are in the RTC_Time's month currently, then it'll default setting the date to 1.
### `setDayOfWeek(void)`
This sets the day of the week based on the date the RTC_Time instance is currently, with the 1 as Sunday being the convention.
### `setDayOfWeek(uint8_t dow)`
This sets the day of the week based on the argument it is fed. If the argument is outside the range of 1 to 7, it'll default to 1.
### `setHour(uint8_t h)`
This sets the hour based on the argument it is fed. If the argument is outside the range of 0 to 23, it'll default to 0.
### `setMinute(uint8_t m)`
This sets the minute based on the argument it is fed. If the argument is outside the range 0 to 59, it'll default to 0.
### `setSecond(uint8_t s)`
This sets the second based on the argument it is fed. If the argument is outside the range 0 to 59, it'll default to 0.
### `getDDayOfWeek(uint16_t y, uint8_t m, uint8_t d) const`
This obtains the day of the week based on the year, month, and date it is fed. This uses the Sakamoto's method outlined [https://en.wikipedia.org/wiki/Determination_of_the_day_of_the_week#Sakamoto's_methods](here). This returns a value between 1 and 7, maintaining 1 as Sunday.
### `getDDayOfWeek(void) const`
This returns the day of the week from 1 to 7 based on the date of the RTC_Time instance.
### `operator++()`
This overloaded prefix increment operator increments the RTC_Time instance by a second, automatically setting minutes, hours, the day of the week, the date, the month, and the year automatically. It'll also handle itself properly with leap years. The intent of this was to reduce the overhead needed to read the time from the DS1307 over and over again, since this is an expensive operation. Instead, it offloads timekeeping to the Arduino, relying on the DS1307 as a backup if the power goes out or the program stops. Using an interrupt and the DS1307's 1 Hz oscillator, the time instance can be kept in step with the DS1307's time without needing to read from it all the time, freeing up the Arduino to do other things. This operator has been overloaded as a `void`, so do not expect anything in return.
### `operator=(const RTC_Time &T)`
This is an overloaded assignment operator, allowing you to copy RTC_Time instances.
### `printTime(void)`
This prints the time to the Serial monitor.