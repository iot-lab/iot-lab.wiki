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

The radio transmission power defines how much energy will be used to transmit a packet.
With bigger transmission power comes larger transmission range (also increased energy consumption).

To limit the reception range, you should set a lower transmission power.
Change the value of `RF2XX_TX_POWER` to a lower `dBm` value, `mXXdBm` means `minus XXdBm`.

#### Configuring ####

In `project-conf.h` set `RF2XX_TX_POWER`:

```C

/* Configure Radio Transmission power
 *   - min     = m17dBm (-17dBm)
 *   - default = 0dBm 
 *   - max     = 3dBm
 * To see all the valid values see `convert_power` function in
 *     openlab/net/phy_rf2xx/phy_rf2xx.c
 */
#define RF2XX_TX_POWER  PHY_POWER_m7dBm
```

+ All valid values for `RF2XX_TX_POWER` with at86rf231 radio is visible in [openlab/net/phy_rf2xx/phy_rf2xx.c](https://github.com/iot-lab/openlab/blob/master/net/phy_rf2xx/phy_rf2xx.c#L994)
+ The radio generic `phy_power_t` definition is available in [openlab/net/phy.h](https://github.com/iot-lab/openlab/blob/master/net/phy.h#L92)


### Setting packet reception rssi threshold  ###

The radio packet reception rssi threshold defines the minimal packet energy where a packet will be received by a node. By default packet with a `RSSI >= -101dBm` can be received by the radio.
However, it can be configured to set a limit to a higher energy (also decrease receiver energy consumption).

With a higher RSSI threshold, only packets with "good reception" will be allowed.
Change the value of `RF2XX_RX_RSSI_THRESHOLD` to a higher `dBm` limit.

> Reference: at86rf231 documentation page 103: http://www.atmel.com/images/doc8111.pdf

#### Configuring ###

In `project-conf.h` set `RF2XX_TX_POWER`:

```C

/* Configure Radio Transmission power
 *   - min     = m101Bm (-101dBm)
 *   - default = m101dBm 
 *   - max     = m48dBm (-48dBm)
 * To see all the valid values see `enum rf2xx_phy_rx_threshold` in
 *     openlab/periph/rf2xx/rf2xx_regs.h
 */
#define RF2XX_RX_RSSI_THRESHOLD  RF2XX_PHY_RX_THRESHOLD__m60dBm
```

All values for `RF2XX_RX_RSSI_THRESHOLD` with at86rf231 radio is visible in [openlab/periph/rf2xx/rf2xx_regs.h](https://github.com/iot-lab/openlab/blob/master/periph/rf2xx/rf2xx_regs.h#L244)