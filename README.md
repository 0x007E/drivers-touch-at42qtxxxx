[![Version: 1.0 Release](https://img.shields.io/badge/Version-1.0%20Release-green.svg)](https://github.com/0x007e/drivers-touch-at42qtxxxx) ![Build](https://github.com/0x007e/drivers-touch-at42qtxxxx/actions/workflows/release.yml/badge.svg) [![License GPLv3](https://img.shields.io/badge/License-GPLv3-lightgrey)](https://www.gnu.org/licenses/gpl-3.0.html)

# `AT42QTXXXX QTouch driver`

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/0x007E/drivers-touch-at42qtxxxx)

This hardware abstracted driver can be used to interact with an [AT42QTXXXX](#additional-information) or any compatible type over `TWI`/`I2C`. The hardware layer is fully abstract an can be switched between different plattforms. The `TWI` library has to impelement the [twi.h](https://0x007e.github.io/drivers-touch-at42qtxxxx/twi_8c.html)-header used in this repository.

## File Structure

![File Structure](https://0x007e.github.io/drivers-touch-at42qtxxxx/at42qtxxxx_8c__incl.png)

```
drivers/
└── touch/
    └── at42qtxxxx/
        ├── at42qtxxxx.c
        └── at42qtxxxx.h

hal/
├── common/
|   ├── defines/
|   |   └── TWI_defines.h
|   └── enums/
|       └── TWI_enums.h
└── avr0/
    └── twi/
        ├── twi.c
        └── twi.h

utils/
├── macros/
|   └── stringify.h
└── systick/
    ├── systick.c
    └── systick.h
```

> The plattform `avr0` can completely be exchanged with any other hardware abstraction library.

## Downloads

The library can be downloaded (`zip` or `tar`), cloned or used as submodule in a project.

| Type      | File               | Description              |
|:---------:|:------------------:|:-------------------------|
| Library   | [zip](https://github.com/0x007E/drivers-touch-at42qtxxxx/releases/latest/download/library.zip) / [tar](https://github.com/0x007E/drivers-touch-at42qtxxxx/releases/latest/download/library.tar.gz) | AT42QTXXXX touch library including all required libraries (including `hal-avr0-twi`). |

### Using with `git clone`

```sh
mkdir -p ./drivers/touch/
git clone https://github.com/0x007E/drivers-touch-at42qtxxxx.git ./drivers/touch
mv ./drivers/touch/drivers-touch-at42qtxxxx                      ./drivers/touch/at42qtxxxx

mkdir -p ./hal/
git clone https://github.com/0x007E/hal-common.git               ./hal
mv ./hal/hal-common                                              ./hal/common

# !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
# Hardware abstraction layer of TWI (Must fit the used plattform)
mkdir -p ./hal/avr0/
git clone https://github.com/0x007E/hal-avr0-twi.git             ./hal/avr0
mv ./hal/avr0/hal-avr0-twi                                       ./hal/avr0/twi
# !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

mkdir -p ./utils/
git clone https://github.com/0x007E/utils-macros.git             ./utils
git clone https://github.com/0x007E/utils-systick.git            ./utils
mv ./utils/utils-macros                                          ./utils/macros
mv ./utils/utils-systick                                         ./utils/systick
```

### Using as `git submodule`

```sh
git submodule add https://github.com/0x007E/drivers-touch-at42qtxxxx.git  ./drivers/touch/at42qtxxxx
git submodule add https://github.com/0x007E/hal-common.git                ./hal/common

# !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
# Hardware abstraction layer of TWI (Must fit the used plattform)
git submodule add https://github.com/0x007E/hal-avr0-twi.git              ./hal/avr0/twi
# !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

git submodule add https://github.com/0x007E/utils-macros.git              ./utils/macros
git submodule add https://github.com/0x007E/utils-systick.git             ./utils/systick
```

## Programming

```c
#include "../lib/hal/PLATFORM/twi/twi.h"
#include "../lib/drivers/touch/at42qtxxxx/at42qtxxxx.h"
#include "../lib/utils/systick/systick.h"

// Called every ~ milli-/microsecond!
ISR(...)
{
	systick_tick();
}

void systick_timer_wait_ms(unsigned int ms)
{
	systick_timer_wait(ms);
}

int main(void)
{
	systick_init();
	timer_init();
	
	twi_init();
	at42qtxxxx_init();
	
	while (1)
	{
		unsigned char temp = at42qtxxxx_key_status_all();

		if((0x01 & (temp>>AT24QTXXXX_Key_S5)))
		{
			// ...
		}

		if(at42qtxxxx_key_status(AT24QTXXXX_Key_S0) == AT24QTXXXX_Key_Status_Touch)
		{
			// ...
		}
	}
}
```

# Additional Information

| Type       | Link                                                                                                        | Description                                     |
|:----------:|:-----------------------------------------------------------------------------------------------------------:|:------------------------------------------------|
| AT42QTXXXX | [pdf](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-9596-AT42-QTouch-BSW-AT42QT1070_Datasheet.pdf) | Seven-channel QTouch® Touch Sensor IC           |

---

R. GAECHTER