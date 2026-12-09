Short for **Wired Equivalent Privacy** is an encryption method introduced by the Institute of Eletrical and Eletronics Engineers ([[IEEE]]) as part of the IEEE [[802.11]] internet standard, certified in [[1997]].

---
WEP (wired equivalent privacy) was designed to protect and maintain data secrecy at the same level as a regular wired network. Wireless connections, by their nature, transfer data via radio waves that can be intercepted. WEP encrypts this data, ensuring that the threat actor cannot decipher its contents, such as via an MITM attack, even if intercepted. This reassures us about the effectiveness of WEP in maintaining data secrecy.

![](https://www.securew2.com/wp-content/uploads/2024/05/1-768x473.png)

Due to US government limits on cryptographic technology exporting, WEP key sizes were initially restricted to a 40-bit key (known as WEP-40) for the 64-bit WEP protocol. However, as these constraints were loosened, the enhanced 128-bit WEP protocol with a 104-bit key (WEP-104) was launched. This evolution in WEP technology, encrypting data with the RC4 stream cipher and verifying it with the CRC-32 checksum, is a testament to the continuous efforts to enhance the security of wireless networks.

![](https://www.securew2.com/wp-content/uploads/2024/05/2-768x379.png)

The 64-bit WEP key consists of ten hexadecimal (base 16) alphanumeric characters, each representing four bits, whereas the 128-bit WEP key consists of 26 hexadecimal alphanumeric characters. These characters are either numerals (0–9) or letters A–F. Using WEP, all traffic is encrypted as a single key, which utilizes a static key. This key is used to connect PCs to a wireless-secured network. Computers on this network can exchange encrypted communications.

