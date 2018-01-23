## Description
The RTC_DS1307 class interfaces the Arduino with the DS1307. Aside from functions for timekeeping, it has functions that interface with its other features.

## Methods
### Constructor
### `RTC_DS1307()`
The constructor for the RTC_DS1307. Under the hood, it just calls `Wire.begin()`.
### Enable/Disable
### `enable()`
This enables the DS1307 module by clearing the CH bit in its 00h timekeeping register. This preserves whatever seconds were written in the register. It returns a boolean of whether or not the transmission was successful. The overall effect is that it allows the DS1307 to keep time by enabling its timekeeping oscillator.
### `disable()`
This disables the DS1307 module by setting the CH bit in its 00h timekeeping register. This preserves whatever seconds were written in the register. It returns a boolean of whether or not the transmission was successful. The overall effect is that it halts the DS1307 timekeeping oscillator.
### `isRunning()`
This checks whether or not the DS1307 module is running by checking the CH bit in its 00h timekeeping register. Returns `true` if the CH bit in 00h is cleared (i.e. the clock is not halted).
### Timekeeping
### `setTime(const RTC_Time& t)`
This sets the time of the DS1307. It requires a RTC_Time instance since its been coded to prevent the DS1307 to be set to a time that is illogical, placing it into undefined behavior. As of right now, this code would re-enable the clock after a call to `disable()`.
### `getTime()`
This reads the time stored on the DS1307 and returns an RTC_Time instance to easily read the time.
### Oscillator
### `enableOscillator(uint8_t f)`
This sets the SQWE (square-wave enable) bit in its 07h control register to one of the four frequencies it can produce based on the argument:
* 0: 1 Hz
* 1: 4.096 kHz
* 2: 8.192 kHz
* 3: 32.768 kHz
You can use this to keep your timekeeping in sync with the module.
### `disableOscillator(uint8_t val)`
This clears the SQWE (square-wave enable) bit in its 07h control register and sets the OUT bit in the 07h register to the value set by the argument:
* 0: OUT = 0
* 1: OUT = 1