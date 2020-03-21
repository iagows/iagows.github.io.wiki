## What is
CRC (Cyclic Redundancy Check) is a checksum algorithm to detect inconsistency of data, e.g. bit errors during data transmission. A checksum, calculated by CRC, is attached to the data to help the receiver to detect such errors.

CRC is based on division. The actual input data is interpreted as one long binary bit stream (divident) which is divided by another fixed binary number (divisor). The remainder of this division is the checksum value. However, reality is a bit more complicated. The binary numbers (divident and divisor) are not treated as normal integer values, but as binary polyonimals where the actual bits are used as coefficients.

Division of polynomials differs from integer division. Without going into detail, the underlying used aritmetic for CRC calculation is based on the XOR (Exclusive-OR) operation.

* The divident is the complete input data (interpreted as binary stream).
* The divisor, also called generator polynomial, is statically defined by the used CRC algorithm. CRC-n using a fixed defined generator polynom with (n+1) bits.
* The CRC checksum value is defined as divident % divisor.

[Source](http://www.sunshine2k.de/articles/coding/crc/understanding_crc.html)

## Example
Input data is the byte 0xC2 = b11000010.

As generator polynomial (=divisor), let's use b100011101.

The divisor has 9 bits (therefore this is a CRC-8 polynomial), so append 8 zero bits to the input pattern.

Align the leading '1' of the divisor with the first '1' of the divident and perform a step-by-step school-like division, using XOR operation for each bit:

```
1100001000000000
 100011101
 ---------
 010011001
  100011101
  ----------
  000101111
     100011101           (*)
     ---------
     001100101
       100011101
       ---------
       010001001
        100011101
        ---------
        000001111 = 0x0F
```

The actual CRC value is 0x0F (15).

Useful observations:

* In each step, the leading '1' of the divisor is always aligned with the first '1' of the divident. This implies that the divisor does not move only 1 bit right per step, but sometimes also several steps (e.g. like in line (*).
* The algorithms stops if the divisor zeroed out each bit of the actual input data (without padding bytes): The input data ranges from column A to H including. In the last step, column H and all prior columns contain 0, so the algorithm stops.
* The remainder (= CRC) is the value 'below' the padding zero bits (column I to P). Because we added n padding bytes, the actual CRC value has also n bits.
* Only the remainder in each step is of interest, the actual division result (quotient) is therefore not tracked at all.