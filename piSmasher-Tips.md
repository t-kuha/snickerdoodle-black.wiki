## Power State

- Check if LED 3, 4, 6 & 9 are turned on

| Part     | POWER EN | POWER GOOD |
|:--------:|:--------:|:----------:|
| Zynq PS  | MIO 20   | MIO 21     |
| Conn.    | J/P3-11  | J/P3-13    |

### Device tree

  <details>
    <summary>Add the following entry:</summary>

  ```device-tree
  / {
      power_en_reg: fixed-regulator-powen {
          compatible = "regulator-fixed";
          regulator-name = "power-en-regulator";
          gpio = <&gpio0 20 GPIO_ACTIVE_HIGH>;
          regulator-min-microvolt = <1800000>;
          regulator-max-microvolt = <1800000>;
          startup-delay-us = <70000>;
          regulator-always-on;
          enable-active-high;
      };
  };
  ```
  </details>

## I2C

- Vivado block design
  - Enable "I2C1" in corresponding MIO24 & 25 in Zynq Processing System

- Connections:

| Part     | I2C SDA | I2C SCL |
|:--------:|:-------:|:-------:|
| Zynq PS  | MIO 24  | MIO 25  |
| Conn.    | J/P3-17 | J/P3-19 |
| PCA9306  | Pin  3  | Pin 4   |
| TDA19988 | Pin 51  | Pin 52  |
| TDA19971 | Pin 27  | Pin 26  |

## HDMI TX

- I2C address of TDA19988 (HDMI transmitter): 0x72

- Control lines:

| Part     | EN        | HS        | VS        | DE        | INT       | LLC (CLK) |
|:--------:|:---------:|:---------:|:---------:|:---------:|:---------:|:---------:|
| Zynq PS  | MIO52     | -         | -         | -         | MIO22     | -         |
| Zynq PL  | -         | Y19       | Y18       | P19       | -         | N18       |
| Conn.    | J/P3-2    | JB/PB2-30 | JB/PB2-32 | JB/PB2-36 | J/P3-14   | JB/PB2-38 |
| TDA19988 | -         | Pin 20    | Pin 22    | Pin 21    | Pin 50    | Pin 4     |
| TPS22954 | Pin 4     | -         | -         | -         | -         | -         |

## HDMI RX

- I2C address of TDA19971 (HDMI receiver)
  - HDMI Receiver Registers: 0x48
  - Asynchronous Module Registers: 0x34

- Control lines:

| Part     | EN        | HS        | VS        | DE        | INT       | LLC (CLK) |
|:--------:|:---------:|:---------:|:---------:|:---------:|:---------:|:---------:|
| Zynq PS  | MIO53     | -         | -         | -         | MIO23     | -         |
| Zynq PL  | -         | G17       | G18       | H17       | -         | H16       |
| Conn.    | J/P3-4    | JA/PA1-32 | JA/PA1-30 | JA/PA1-36 | J/P3-12   | JA/PA1-38 |
| TXS0108  | Pin 10    | -         | -         | -         | -         | -         |
| TDA19971 | -         | Pin 28    | Pin 29    | Pin 30    | PIN 25    | Pin 31    |

- Audio

| Part     | SCLK      | LRCLK     | S0        | S1        | S2        | S3        |
|:--------:|:---------:|:---------:|:---------:|:---------:|:---------:|:---------:|
| Zynq PS  | -         | -         | -         | -         | -         | -         |
| Zynq PL  | K14       | J14       | H18       | F17       | E17       | D18       |
| Conn.    | JA/PA2-20 | JA/PA2-18 | JA/PA1-37 | JC/PC1-13 | JC/PC1-17 | JC/PC1-19 |
| TXS0108  | Pin A/B6  | Pin A/B5  | Pin A/B4  | Pin A/B3  | Pin A/B2  | Pin A/B1  |
| TDA19971 | Pin 66    | Pin 67    | Pin 68    | Pin 69    | PIN 70    | Pin 71    |


## USB

- Vivado block design
  - 1: Enable "USB 0" of Zynq Processing System
  - 2: Check GPIO 16 in "USB PHY Reset" (this is used to reset USB3315 (USB2.0 transceiver) & USB2514 (Hub IC))

- Linux Kernel configuration
  - Enable ``CONFIG_USB_HUB_USB251XB``
  - Optional: Enable ``CONFIG_FUSE_FS`` to support exFAT file system

- Device tree

  <details>
    <summary>Add following entry:</summary>

  ```device-tree
  #include <dt-bindings/gpio/gpio.h>
  / {
      /* USB */
      usb_phy0: phy0 {
          compatible = "usb-nop-xceiv";
          /*compatible = "ulpi-phy";*/
          #phy-cells = <0>;
          view-port = <0x170>;
          drv-vbus;
      };
  };
  
  &i2c1 {
      status = "okay";
      clock-frequency = <100000>;
      #address-cells = <1>;
      #size-cells = <0>;
  
      usb2514b@2c {
          compatible = "microchip,usb2514b";
          reg = <0x2c>;
          reset-gpios = <&gpio0 16 GPIO_ACTIVE_LOW>;
      };
  };
  
  &usb0 {
      status = "okay";
      dr_mode = "host";
      usb-phy = <&usb_phy0>;
  };
  ```
  </details>

- Plug a USB device (ex. Thumb drive) to one of USB ports & check if LED7 is turned on (orange)
