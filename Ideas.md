This is a collection of ideas for [Google Summer of Code](https://www.google-melange.com/). Alternatively you are welcome to submit your own ideas. Please refer to the [Getting Started](https://github.com/Nitrokey/wiki/wiki/Getting-Started) page and discuss your plans at our [development mailinglist](https://lists.nitrokey.com/mailman/listinfo/dev).

## Support for Universal 2nd Factor (U2F, FIDO Alliance)
**Description**: Implement support for the FIDO Alliance's U2F token.

**Tasks Involved**:
* Get familiar with the U2F specification
* Draft an approach to integrate U2F to the Crypto Stick
* Implement U2F to the firmware
* Implement U2F support into the Crypto Stick Tool
* Test

**Priority**: High

**Difficulty**: High

Links: [1](http://fidoalliance.org/specifications), [2](http://www.computer.org/cms/Computer.org/ComputingNow/pdfs/AuthenticationAtScale.pdf), [3](https://github.com/google/u2f-ref-code), [4](https://demo.yubico.com/u2f.php)

## One Time Password Optimization

**Description**: Our current One Time Password (OTP) implementation has a few shortcomings:
* OTP tokens' length is too short to support 320 bit tokens
* The code quality can be improved (e.g. by removing pointers)
* The challenge-responds version of OTP called OCRA isn't implemented
The objective of this project is to fix these shortcomings.

**Tasks Involved**:
* Refactor the code and comply to Nitrokey's code styles
* Increase the maximum length of OTP tokens to 320 bit.
* Add [OCRA](https://tools.ietf.org/html/rfc6287) feature to OTP
* Update the client tool to support OCRA
* Test

**Priority**: High

**Difficulty**: High

##Secure firmware update

**Description**: The purpose is to prevent (or make it more difficult) flashing of malicious firmware when an attacker has access to the device for a short time. Legitimate firmwares would be signed with a firmware signing key. Crypto Stick would be shipped with the public signing key. User downloads a signed firmware update for their device, and loads it onto the Crypto Stick. Crypto Stick verifies the signature, ensuring that the firmware is authentic. If it is, the firmware updates itself, otherwise it rejects it. The entire logic might be implemented in a separate boot loader either for the current STM32-based Crypto Stick 1.4 or for the new Crypto Stick 2 which is Atmel AT43UC-based.

**Tasks Involved**:
* Get familiar with Crypto Stick's firmware.
* Decide for a bootloader to use
* Get the bootloader running
* Integrate hash- and RSA signature verification functions
* Implement load-firmware function
* If necessary: write client tool to send new firmware to Crypto Stick
* Test

**Priority**: Medium

**Difficulty**: High

Links: [1](https://code.google.com/p/stm32bootloader/), [2](https://www.mikrocontroller.net/topic/237603), [3](https://www.mikrocontroller.net/topic/67047), [4](https://www.mikrocontroller.net/articles/Bootloader), [5](http://no-passwd.net/askbot/question/34/how-gnuk-supports-firmware-upgrade/)
