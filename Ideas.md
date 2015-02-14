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
* OTP tokens' length is limited and long tokens can't be used
* The code quality can be improved (e.g. by removing pointers)
* The challenge-responds version of OTP called OCRA isn't implemented
The objective of this project is to fix these shortcomings.

**Tasks Involved**:
* Refactor the code and comply to Nitrokey's code styles
* Increase the maximum length of OTP tokens.
* Add OCRA feature to OTP
* Update the client tool to support OCRA
* Test

**Priority**: High

**Difficulty**: High