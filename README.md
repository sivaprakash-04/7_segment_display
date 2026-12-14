
# BCD to 7-Segment Display

**Project by:** SIVA PRAKASH M  
**Platform:** Tinkercad Circuits  
**Main IC:** CD4511 BCD Decoder

## 1. Project Overview
This project converts BCD input into decimal digits.
Four switches provide the binary input.
The CD4511 IC decodes the input signals.
A seven-segment display shows digits from 0 to 9.

## 2. Problem Statement
Binary inputs cannot directly display decimal numbers.
A decoder is needed to control display segments.
Each segment must glow in the correct combination.

## 3. Proposed Solution
The CD4511 converts 4-bit BCD into seven outputs.
These outputs control the display segments (a–g).
The display shows the corresponding decimal digit.

## 4. Components Used
- CD4511 Decoder IC – 1
- Common-cathode 7-segment display – 1
- Input switches – 4
- 220Ω resistors – 7
- 1kΩ resistors – 4
- Breadboard – 1
- Power supply – 1
- Connecting wires – As required

## 5. Working Principle
1. Four switches provide BCD input.
2. A is the LSB and D is the MSB.
3. CD4511 processes the four input bits.
4. Seven outputs control segments a to g.
5. Resistors limit the segment current.
6. The display shows the decimal number.

## 6. Circuit Construction
- Placed components on the virtual breadboard.
- Connected four switches to BCD inputs.
- Connected the switches through input resistors.
- Connected CD4511 outputs to display segments.
- Added 220Ω current-limiting resistors.
- Connected power supply and ground.
- Configured the IC control pins.
- Created the circuit in Tinkercad.

## 7. BCD Input Table
| Decimal | D C B A |
|---:|:---:|
| 0 | 0000 |
| 1 | 0001 |
| 2 | 0010 |
| 3 | 0011 |
| 4 | 0100 |
| 5 | 0101 |
| 6 | 0110 |
| 7 | 0111 |
| 8 | 1000 |
| 9 | 1001 |

## 8. Testing
- Tested valid BCD inputs from 0 to 9.
- Checked the displayed decimal digits.
- Verified segment connections.
- Checked power and ground connections.
- Confirmed the common-cathode display type.

## 9. Problems and Solutions
- Blank display: Check power and control pins.
- Wrong digit: Check BCD input order.
- Missing segments: Check wiring and resistors.
- Unstable output: Avoid floating inputs.
- No display output: Check IC and display connections.

## 10. Result
The circuit converts BCD inputs into decimal digits.
The seven-segment display shows the decoded output.

## 11. Conclusion
This project demonstrates BCD conversion.
I learned decoder IC operation and display interfacing.
I gained practical digital electronics experience.
I also learned circuit simulation using Tinkercad.

---
**Developed by:** SIVA PRAKASH M  
**Project:** BCD to 7-Segment Display
