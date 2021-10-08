## I2C

- Vivado block design
  - Enable "I2C1" in corresponding MIO24 & 25 in Zynq Processing System

- Connection:

| Part     | I2C SDA | I2C SCL |
|:--------:|:-------:|:-------:|
| Zynq PS  | MIO 24  | MIO 25  |
| Conn.    | J/P3-17 | J/P3-19 |
| PCA9306  | Pin  3  | Pin 4   |
| TDA19988 | Pin 51  | Pin 52  |

## HDMI TX

| Part     | EN        | HS        | VS        | DE        | INT       | LLC       |
|:--------:|:---------:|:---------:|:---------:|:---------:|:---------:|:---------:|
| Zynq PS  | MIO52     | -         | -         | -         | MIO22     | -         |
| Zynq PL  | -         | Y19       | Y18       | P19       | -         | N18       |
| Conn.    | J/P3-2    | JB/PB2-30 | JB/PB2-32 | JB/PB2-36 | J/P3-14   | JB/PB2-38 |
| TDA19988 | -         | Pin 20    | Pin 22    | Pin 21    | Pin 50    | Pin 4     |
| TPS22954 | Pin 4     | -         | -         | -         | -         | -         |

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
