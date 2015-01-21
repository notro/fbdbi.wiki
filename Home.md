**2015-01-21**  
FBTFT is now in Linux staging: https://github.com/notro/fbtft/wiki/Development  
Because of this, fbdbi development has ceased, and will be incorporated upstream instead.

-------------

This is to be the next generation [FBTFT](https://github.com/notro/fbtft) developed with the intention of getting it included in the kernel.
Currently in early development. The interfaces haven't settled yet.

Some early docs:
```
fbdbi - fbdev framework for MIPI DBI type 1 compatible controllers and
        controllers with similar interface and register behaviour.

MIPI Display Bus Interface type 1 controllers have onboard video memory that is scanned out to the panel.
Thus the main concern of the driver is to keep the fbdev framebuffer in sync with the controllers framebuffer.
Most controllers support RGB565 and RGB666 color format.
Additionally most controllers support hardware rotation.

The full stack consists of the following layers:

+-----------------------------+
|          fbdev              |
+-----------------------------+
|          fbdbi              |
+-----------------------------+
|      Display driver         |
+---+-------------------------+
|   |   Controller code       |
|   +-------------------------+
|         lcdreg              |
+-----------------------------+
|  Interface (SPI, parallel)  |
+-----------------------------+
|      LCD controller         |
+-----------------------------+
|      Display panel          |
+-----------------------------+

Example (maybe side-by-side?):
+-----------------------------+
|          fbdev              |
+-----------------------------+
|          fbdbi              |
+-----------------------------+
|        mi0283qtfb           |
+---+-------------------------+
|   |    mipi-dbi             |
|   +-------------------------+
|       lcdreg-spi            |
+-----------------------------+
|         SPI bus             |
+-----------------------------+
| ILI9341 (MIPI DBI compat.)  |
+-----------------------------+
|        MI0283QT-9           |
+-----------------------------+


fbdbi module
------------
The fbdbi module provides a simplified view of the fbdev graphics subsystem.
This is done through struct fbtft_display which holds display/controller specific configuration and operations.
The main function of this module apart from the framebuffer setup, is to serialize all framebuffer changes into the update() function call.
Partial updates are supported.


lcdreg module
--------------
This provides an abstraction of the register inside the LCD controller.
Bus/interface specific modules hook into this.


LCD controller
---------------
Each supported controller has a library module with an init function that returns a struct fbtft_display matching the controller.
The display driver has to provide the poweron() function which sets up the LCD controller.
Many controllers are MIPI DBI/DCS compliant and are supported by the mipi_dbi module.


Ref:
- MIPI Alliance Standard for Display Bus Interface

```
