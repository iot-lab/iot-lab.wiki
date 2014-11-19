For contiki:

in project-conf.h:

```C
#define RF2XX_TX_POWER  PHY_POWER_3dBm

/*
 * default=0dBm, max=5dBm, min=m30dBm.
 * all available values: see openlab/net/phy.h
 * effective max value: 3dBm (openlab/net/phy_rf2xx/phy_rf2xx.c)
 */
```