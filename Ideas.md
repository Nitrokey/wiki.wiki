This is a collection of ideas for [Google Summer of Code](https://www.google-melange.com/). Alternatively you are welcome to submit your own ideas. Please refer to the [Getting Started](https://github.com/Nitrokey/wiki/wiki/Getting-Started) page and discuss your plans at our [development mailinglist](https://lists.nitrokey.com/mailman/listinfo/dev).

#Firmware Enhancements

## Support for Universal 2nd Factor (U2F, FIDO Alliance)
**Description**: Implement support for the FIDO Alliance's U2F token.

**Tasks Involved**:
* Get familiar with the U2F specification
* Draft an approach to integrate U2F to the Nitrokey
* Implement U2F to the firmware
* Implement U2F support into the Nitrokey App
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

**Description**: The purpose is to prevent (or make it more difficult) flashing of malicious firmware when an attacker has access to the device for a short time. Legitimate firmwares would be signed with a firmware signing key. Nitrokey would be shipped with the public signing key. User downloads a signed firmware update for their device, and loads it onto the Nitrokey. Nitrokey verifies the signature, ensuring that the firmware is authentic. If it is, the firmware updates itself, otherwise it rejects it. The entire logic might be implemented in a separate boot loader either for the current STM32-based Nitrokey Pro or for the new Nitrokey Storage which is Atmel AT43UC-based.

**Tasks Involved**:
* Get familiar with Nitrokey's firmware.
* Decide for a bootloader to use
* Get the bootloader running
* Integrate hash- and RSA signature verification functions
* Implement load-firmware function
* If necessary: write client tool to send new firmware to Nitrokey
* Test

**Priority**: Medium

**Difficulty**: High

Links: [1](https://code.google.com/p/stm32bootloader/), [2](https://www.mikrocontroller.net/topic/237603), [3](https://www.mikrocontroller.net/topic/67047), [4](https://www.mikrocontroller.net/articles/Bootloader), [5](http://no-passwd.net/askbot/question/34/how-gnuk-supports-firmware-upgrade/)

##One Time Passwords for GNUK

**Description**: Migrate the existing One Time Password (OTP) feature to GNUK. OTP is a two-factor authentication mechanism which got some traction. It works with Gmail, Google Apps, Facebook, Dropbox, AWS and more. We implemented OTP on Nitrokey's firmware during GSOC 2012. Now we are planning to port this feature to GNUK firmware as well. GNUK will be used for a Nitrokey Light. Both systems are STM32 based.

**Tasks Involved**:
* Get familiar with Nitrokey's firmware and GNUK.
* Integrate USB Composite Device to GNUK
* Migrate the OTP functions from Nitrokey to GNUK
* Test

**Priority**: Medium

**Difficulty**: Medium

##OpenCoin Wallet

**Description**: Similar to a BitCoin wallet, build a hardware wallet for OpenCoin's digital cash system. Its purpose is to protect the cash in the hardware device and render malware useless. Nitrokey Pro's STM32 is suggested as a hardware platform.

**Tasks Involved**: 
* Plan the architecture
* Discuss and agree on an approach with mentor
* Implement the firmware
* Implement a client tool as a GUI to manage the hardware wallet
* Test

**Priority**: Medium

**Difficulty**: High

#Application and Integration

##GUI Optimization

**Description**: The Nitrokey App allows administrating and using the Nitrokey. It's based on QT5 and runs on Linux, Windows and MacOS. The App looks a bit odd and should be improved to a perfect look and to provide a super-easy user experience. As a starting point you may want to take a look to the existing [tickets](https://www.assembla.com/spaces/cryptostick/tickets), the ones assigned to the UI.

**Tasks Involved**:
* Plan how to improve the user experience; create mockups.
* Add a "wizard" to initialize Nitrokey devices
* Optimize GUI
* Migrate to Android, change App where necessary
* Test

**Priority**: High

**Difficulty**: Low

##Android port

**Description**: The Nitrokey App allows administrating and using the Nitrokey. It's based on QT5 and runs on Linux, Windows and MacOS. The App should be migrated to Android which includes changes to the GUI and maybe underlaying system.

**Tasks Involved**:
* Plan how the GUI should look like; create mockups.
* Analyze system dependencies and necessary changes
* Migrate the App to Android
* Test

**Priority**: Medium

**Difficulty**: Medium

##Secure eCash Server based on MirageOS

[OpenCoin](http://opencoin.org/) is a related open source project to build an anonymous digital cash system. [MirageOS](http://openmirage.org/) is a unikernel for secure and small dedicated systems. This project is to implement a secure server for OpenCoin based on MirageOS and integrate the Nitrokey. The server would perform the following activities: receive a token, verify its integrity, create a new token, sign it by calling the Nitrokey, store the old token in an external DB, send back the new token.

**Tasks Involved**:
* Get familiar with the OpenCoin protocol and MirageOS
* Agree the architecture with mentor
* Implement the external web interfaces
* Implement JSON parsing and token structures etc.
* Implement SHA2 hashing and RSA signature validation, preferrable by utilizing existing libraries.
* Integrate Nitrokey (e.g. device driver)
* Documentation, testing

**Priority**: Medium

**Difficulty**: High

