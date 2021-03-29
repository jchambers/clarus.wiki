# Overview

[BinHex 4.0 Definition - Peter N Lewis, Aug 1991.](https://files.stairways.com/other/binhex-40-specs-info.txt) provides the best description of the BinHex 4.0 file format I've found so far. For other sources, please see the [[Bibliography]].

Peter N Lewis' description appears to be mostly accurate, but has a few errors and omissions (the omissions probably just weren't relevant back in 1991). One missing detail: it doesn't call out a character encoding for filenames. Filenames in all of the files I've checked appear to use MacRoman encoding.

The description also includes a section on CRC checksums; that section appears to be mostly correct, but has one significant error I found in testing:

> When encoding, include two bytes of `0x00` where the CRC should be, and use them in the calculation of the CRC before writing it to the file. Similarly, when decoding, calculate the CRC over all the bytes in the fork (header, data, or resource) except the last two CRC bytes, then continue the CRC calculation with two `0x00` bytes, then compare it to the CRC stored in the file.

In practice, it appears that decoders should _not_ include two trailing `0x00` bytes at the end of the data stream when calculating checksums; checksum calculation should stop with the last byte of the data stream. Similarly, encoders should _not_ include two `0x00` bytes when producing their checksums.

The CRC16 parameters used by BinHex 4.0 are also named `CRC-16-CCITT-ZERO` and `XMODEM` in some places.

# Open questions

- Can we always count on filenames being in MacRoman encoding?
- There's a trailing `0` after the name in the header. Is that a null terminator? Peter N Lewis doesn't call it out either way, and [RFC 1741](https://tools.ietf.org/html/rfc1741) calls it "version," but doesn't say what it's a version of or what the legal values are. Could this actually be a character encoding identifier?
  - [TN1150](https://developer.apple.com/library/archive/technotes/tn/tn1150.html) uses `0` as the ID for the MacRoman encoding; could this byte be an encoding identifier?
- Is there a definition for earlier BinHex (1.0 and 2.0) formats floating around somewhere?