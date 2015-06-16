This page explains two solutions to limit the M3/A8-M3 nodes connectivity.

 * Decrease the transmission power
 * Set a minimal energy level for packet reception

Explainations for Contiki
-------------------------

Configuring the radio implies adding a `project-conf.h` and setting `#define RF2XX_` values.

In the example `Makefile` add the following line to take `project-conf.h` into account:

```Makefile
CFLAGS+= -DPROJECT_CONF_H=\"project-conf.h\"
```

### Setting Transmission power ###



In `project-conf.h`:

```C

/* Configure Radio Transmission power
 *   - min     = m17dBm (-17dBm)
 *   - default = 0dBm 
 *   - max     = 3dBm
 * To see all the valid values see `convert_power` function in
 *     openlab/net/phy_rf2xx/phy_rf2xx.c
 */
#define RF2XX_TX_POWER  PHY_POWER_3dBm
```

+ All valid values for `RF2XX_TX_POWER` with at86rf231 radio is visible in [openlab/net/phy_rf2xx/phy_rf2xx.c](https://github.com/iot-lab/openlab/blob/master/net/phy_rf2xx/phy_rf2xx.c#L994)
+ The radio generic `phy_power_t` definition is available in [openlab/net/phy.h](https://github.com/iot-lab/openlab/blob/master/net/phy.h#L92)


```