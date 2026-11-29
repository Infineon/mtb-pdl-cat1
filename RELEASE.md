# MTB CAT1 Peripheral Driver Library v3.26.0

Please refer to the [README.md](./README.md) and the
[PDL API Reference Manual](https://infineon.github.io/mtb-pdl-cat1/pdl_api_reference_manual/html/index.html)
for a complete description of the Peripheral Driver Library.

## Implementation Details


## Personality Changes
* Updated Personalities:
  * platform:
    * ilo-4.0.cypersonality (Added read of ILO accuary from device-db clock data)
    * imo-4.0.cypersonality (Added read of IMO accuary from device-db clock data)
    * debug-2.0.cypersonality (Removed the unsupported Serial Trace (SWO) option for XMC7100, XMC7200, TRAVEO&trade; T2G Body High, and TRAVEO&trade; T2G Cluster devices)
* New personality versions:
  * peripheral:
     * hppass_sar_seq_grp-3.0.cypersonality (Fixed the minimum HPPASS SAR Sample Timer requirement for AROUTE/GPIO muxed channels being calculated too low; the warning is no longer shown when the muxed channel selection is fixed and does not switch)
     * hppass_sar_mux_sampler-2.0.cypersonality (Added internal support for detecting a fixed, non-switching muxed channel selection, used by hppass_sar_seq_grp-3.0.cypersonality)


## Updated Drivers

* [LVD HT 1.30](https://infineon.github.io/mtb-pdl-cat1/pdl_api_reference_manual/html/group__group__lvd__ht.html)


## Known Issues

* TRAVEO&trade; CYT6BJ8DDE with the second flash controller (FLASHC1): Some SROM flash operations are not available or do not correctly target FLASHC1. In particular, work-flash programming through the native ProgramWorkFlash opcode, blank check, hash calculation, checksum targeting, and erase resume are affected; an unblocked FLASHC1 erase may fail. As a workaround for supported operations, use a PDL adaptation that selects the existing FLASHC1 opcodes by controller/address: ProgramRowStart2 (0x09) for row programming, EraseSectorStart2 (0x1C) for sector erase, and EraseSuspend2 (0x25) for erase suspend. Work-flash programming can be emulated with repeated 32-bit ProgramRowStart2 writes, subject to normal alignment and programming constraints. No workaround is currently available for FLASHC1 hash calculation, blank check, checksum, or erase resume; avoid relying on these APIs for FLASHC1 until the SROM support is fixed.
* Crypto: With Arm Compiler 6, Cy_Crypto_Core_Hkdf() may cause a HardFault (unaligned access) when the data cache is not enabled. The HMAC state in Cy_Crypto_Core_V2_Hkdf_Expand() is not 4-byte aligned on the stack. The workaround: add CY_ALIGN(4) to the stack arrays t_t, hmacState_t and hmacBuffer_t in cy_crypto_core_hkdf_v2.c.
* The System Clock diagram shows incorrect IMO and ILO clock source frequencies for the following device families: XMC5100, XMC5300, TRAVEO&trade; T2G CYT3DL, CYT4DN, CYT2BL, and CYT2CL. Refer to the respective device datasheets for the correct values.
* TRAVEO&trade; T2G CYT4DN: Some Fault numbers defined in cy_en_SysFault_source_t for CAT1C do not match the device fault numbers.
* CAT1A: In device-configurator, certain IP is not completely available for some devices as some combinations of pin connections are not valid.
  * CYT2BL4BAS/CYT2BL4CAE: SCB6 is complete only for UART, cannot support I2C, EZI2C, or SPI.
  * CYT2BL3CAE, CYT2B7CAE: SCB1 is complete only for UART, cannot support I2C, EZI2C, or SPI.
  * On the following devices: CAN FD 0 Channel 3, CAN FD 1 Channel 1, CAN FD 1 Channel 3 is not available (no signal for CAN Rx Pin available).
    * CYT2BL4BAS, CYT2BL3CAE, CYT2BL3CAS, CYT2BL4CAE, CYT2BL3BAE, CYT2BL4BAE, CYT2BL4CAS, CYT2BL3BAS, CYT2B73BAS, CYT2B73CAS, CYT2B73BAE
* TRAVEO&trade; T2G CYT2B7, CYT2B9, and CYT2BL: Does not support emulated eeprom.
* CAT1A: On soft reset, user need to reset back up domain using Cy_SysLib_ResetBackupDomain() to receive Cy_RTC_CenturyInterrupt() callback on Century roll over.
* On building with tools 2.2, user get warning related to the older version of tools used. To avoid this warning, user is advised to migrate to newer tools version or keep working with previous version of this library.  The warning generated is as follows:
  * _#warning "(Library) The referenced 'device support library' contains newer content than is supported. Either downgrade the version of the 'device support library' referenced or upgrade the version of tools being used_
* Design configuration will not be auto migrated from smartio-3.0.cypersonality to smartio-4.0.cypersonality. So, existing projects should use smartio-3.0.cypersonality. New projects can make use of smartio-4.0.cypersonality which includes additional improvements.
* PSOC C3:
  * Overriding Cy_SysLib_ProcessingFault() function in the Non-Secure application does not work.
  * DFU flow: P2_3 is not configurable in the Non-secure application. The workaround: Do not configure/use P2_3 in the design when moved to Non-Secure Trustzone.
  * The Serial Trace feature is not available on the PSOC C3.
  * The application may fault when it was configured to start from RAM.
  * There is a hardware issue related to HRPWM activation on TCPWM block. The workaround for the PSOC C3 device with HRPWM feature available is described in the Cy_TCPWM_PWM_Init() documentation. The device-configurator will generate appropriate code for TCPWM to activate HRPWM on the device on which this feature is available.
  * When the core is clocked from the FLL the device might goes to HardFault. The flash wait states are calculated for the best performance and accurate Core clock. The recommendation is to avoid clocking the core from the FLL clock.
  * Flash refresh feature is not working.


## Defect Fixes
* PSOC 6: Cy_PDL_Init() applies the errata fix to avoid wake-up failure and/or an unexpected reset after the device enters Deep Sleep power mode.

See the Changelog section of each Driver in the [PDL API Reference](https://infineon.github.io/mtb-pdl-cat1/pdl_api_reference_manual/html/modules.html) for all fixes and updates.

## Supported Software and Tools

This version of PDL was validated for compatibility with the following Software and Tools:

| Software and Tools                                                            | Version      |
| :---                                                                          | :----        |
| ModusToolbox&trade;                                                           | 3.9.0        |
| [Infineon Core Library](https://github.com/Infineon/core-lib)                 | 1.8.0        |
| [Device Database](https://github.com/Infineon/device-db)                      | 4.42.0       |
| CMSIS                                                                         | 6.1.1        |
| GCC Compiler                                                                  | 14.2.1       |
| IAR Compiler                                                                  | 9.50.2       |
| ARM Compiler 6                                                                | 6.22.0       |
| FreeRTOS                                                                      | 10.6.203     |

## More information

* [Peripheral Driver Library README.md](./README.md)
* [Peripheral Driver Library API Reference Manual](https://infineon.github.io/mtb-pdl-cat1/pdl_api_reference_manual/html/index.html)
* [ModusToolbox Software Environment, Quick Start Guide, Documentation, and Videos](https://www.infineon.com/cms/en/design-support/tools/sdk/modustoolbox-software/)
* [ModusToolbox Device Configurator Tool Guide](https://www.infineon.com/row/public/documents/30/44/infineon-infineon-device-configurator-user-guide-usermanual-en.pdf)
* [AN210781 Getting Started with PSOC 6 MCU with Bluetooth Low Energy (BLE) Connectivity](https://www.infineon.com/dgdl/Infineon-AN210781_Getting_Started_with_PSoC_6_MCU_with_Bluetooth_Low_Energy_(BLE)_Connectivity_on_PSoC_Creator-ApplicationNotes-v05_00-EN.pdf?fileId=8ac78c8c7cdc391c017d0d311f536528)
* [PSOC 6](https://www.infineon.com/cms/en/product/microcontroller/32-bit-psoc-arm-cortex-microcontroller/psoc-6-32-bit-arm-cortex-m4-mcu/)
* [CYW20829](https://www.infineon.com/cms/en/product/promopages/airoc20829)
* [TRAVEO&trade; T2G body MCU family](https://www.infineon.com/products/microcontroller/32-bit-traveo-t2g-arm-cortex/for-body/)
* [TRAVEO&trade; T2G cluster MCU family](https://www.infineon.com/products/microcontroller/32-bit-traveo-t2g-arm-cortex/for-cluster/)
* [XMC7000](https://www.infineon.com/cms/en/product/microcontroller/32-bit-industrial-microcontroller-based-on-arm-cortex-m/32-bit-xmc7000-industrial-microcontroller-arm-cortex-m7/)
* [Infineon](http://www.infineon.com)


---
© Infineon Technologies AG or an affiliate of Infineon Technologies AG, 2020-2026.
