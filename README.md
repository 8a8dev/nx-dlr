# NX-DLR: decoding Motorola DLR/DTR walkie voice on a HackRF

By NX Services (Nexlify LLC), Vancouver, WA. 31 December 2026. Page: [localnx.com/nx-dlr](https://localnx.com/nx-dlr/)

We decoded the voice on Motorola DLR/DTR 900 MHz walkies and built a decoder that runs on a HackRF One with a PortaPack, no PC needed.

We looked for anyone who had published this before and found nobody. [OnAir SDR](https://on-air.dev/modes/motorola-dtr-900-mhz-fhss/) maps the hops but says voice is never decoded. A long [myGMRS thread](https://forums.mygmrs.com/topic/2516-motorola-dtr-and-dlr-series-900mhz-fhss-digital-radios/) says the codec is VSELP. It’s AMBE+2.

## The signal

|  |  |
| --- | --- |
| Channels | 50, every 500 kHz from 902.525 to 927.475 MHz |
| Hopping | New channel every 90 ms, about 85 ms on air |
| Modulation | 8-FSK, 3200 symbols/s, tones 3200 Hz apart, about 27 kHz wide |
| Bits | 3 per symbol; tone number in plain binary, lowest tone = 0 |
| Voice sync | `7 0 2 0 3 2 1 1 3` |
| Encryption | None on the radios we recorded |

The first nine or so 8-tone hops of a call carry no voice and fail the checksum.

## One hop

About 6 symbols of preamble, 9 of sync, then 256 of payload. Lay the payload out in 8 rows of 32 and read it down the columns.

![Payload of one voice hop: 8 rows of 32 symbols, read down the columns](images/hop.png)

## Three hops = 270 ms of speech

Three hops carry 12 voice frames of 49 bits, 22.5 ms each. The bits are split into three classes by how much they matter to the sound.

| Class | Bits per frame (even / odd) | Bits in 3 hops | Error correction | Sent |
| --- | --- | --- | --- | --- |
| I | 10 / 9 | 114 | Rate 1/3 + CRC | 3 times |
| II | 16 / 16 | 192 | Rate 2/3 | Twice |
| III | 23 / 24 | 282 | None | Twice |

Class I is the same in all three hops. Classes II and III are cut into parts A, B and C, and each hop carries two of them:

| Hop | First part | Second part |
| --- | --- | --- |
| 0 | A | B |
| 1 | A | C |
| 2 | B | C |

So you can lose any one hop and still have every bit.

Hops aren’t numbered as far as we can tell. To find where a block starts, compare neighbours. If class I changed, a new block began. If it’s the same and the first parts match, that’s hops 0 and 1. If the second parts match, it’s 1 and 2.

## Class I

126 symbols, one input bit each. Convolutional code, K = 5, octal generators 25, 33, 37 (25 gives the top bit). It starts and ends in state 0.

Input bits 0–113 are voice, 114 is 0, 115–121 are the CRC, 122–125 are 0. The CRC uses voice bit i as the coefficient of x^i, and input bit 115 + k is the coefficient of x^k in the remainder:

```math
g(x) = x^7 + x^6 + x^4 + 1, \qquad \mathrm{crc}(x) = x^7 \sum_{i=0}^{113} d_i\, x^i \bmod g(x)
```

Each pair of frames takes 19 voice bits: 10 for the even frame, then 9 for the odd one.

## Class II and III

Class II codes two bits per symbol. XOR one entry for the current pair with one for each of the two pairs before it:

```python
code = [(0,0,0), (3,5,3), (5,4,6), (6,1,5)]
symbol = code[pair[t]][0] ^ code[pair[t-1]][1] ^ code[pair[t-2]][2]
```

That’s 96 data pairs (high bit first), 2 zero pairs and a filler symbol, 99 in all. Symbol n belongs to part A, B or C by n mod 3.

Class III is raw bits, 32 symbols per part. A part holds four frames: 23 bits, 24 bits, a filler 0, then 23, 24 and another filler 0.

This gives the position in the payload (0–255). `second` is 0 or 1 for the hop’s first or second part:

```python
def class2(second, n):            # n = 0..98
    k = n // 3 - 1
    if k < 0:
        return 239 if second else 207
    return 16 + k // 4 + 32 * (2 * (k % 4) + second)

def class3(second, k):            # k = 0..31
    return 24 + 4 * second + k // 8 + 32 * (k % 8)
```

## Bits to AMBE+2

For each frame, put its class I, II and III bits in one list, 0–48. Then pick the nine codec numbers out of it, top bit first:

| Number | Bits | Positions in the list |
| --- | --- | --- |
| Pitch | 7 | 0 1 2 3 10 25 37 |
| Voicing | 5 | 7 11 12 13 38 |
| Gain | 5 | 4 5 6 9 48 |
| Spectrum b3 | 9 | 14 15 16 17 18 19 20 21 39 |
| Spectrum b4 | 7 | 26 27 28 29 40 41 42 |
| Spectrum b5 | 5 | 23 8 22 24 43 |
| Spectrum b6 | 4 | 30 31 32 44 |
| Spectrum b7 | 4 | 33 34 35 45 |
| Spectrum b8 | 3 | 36 46 47 |

The tables behind these numbers are the P25 Phase 2 ones (mbelib’s 3600x2450). The only difference is time: P25 frames are 20 ms and these are 22.5 ms, so 180 samples at 8 kHz.

## On the HackRF

The radio never retunes. It sits at 914.9055 MHz and takes 19.2 MS/s with the filter at 28 MHz. The band is wider than that, so the outer channels fold back in. We picked the centre so that they land between the other channels.

We don’t need the hop order either. Between hops the chip runs a 512-point FFT over and over. When a channel lights up, it mixes that one down to 38.4 kHz (12 samples per symbol) and stores the hop. The first 5 ms are enough to throw out other gadgets. After one good hop it knows when the next is due.

Every symbol gets a score for each of the 8 tones, based on how noisy the signal is right there. Scores from repeated hops are added before error correction. Two bad copies can still make a good one.

## How we got there

1. We recorded real walkies and measured the tones, timing and sync.
2. The class I code came out of the raw symbols, separately in two recordings.
3. The sizes we measured matched Motorola patent [US 6,970,519](https://patents.google.com/patent/US6970519B2/en), which describes voice over 900 MHz hopping radios. Its text doesn’t name a product. It also doesn’t give the sync, the code generators, the CRC polynomial, the exact codec or how its bits map.
4. 120 decodes with P25 and D-STAR tables gave no words that held up. The tables weren’t the problem, the bit order was. Once the bits sat in the right P25 fields, there was speech.
5. We checked it with a speech recognizer. The first version that worked gave 8 words that survived distorting the audio. The same frames shuffled gave 0.

## A real block, raw to voice

![Spectrum of 2.8 seconds of the 900 MHz band with 31 hops of one call marked](images/raw_band.png)

2.8 seconds of our raw recording. The boxes are the hops of one call. Channels outside this range show up folded in from the other edge.

This comes from our recording of 30 December 2026, 17:21. Three hops, starting at 137.092 s, on channels 24, 13 and 24 (counting from 0). These are the 256 payload symbols of each, straight off the air:

```text
0050225441737453451710000202222274031265011535426663063027660527362231743714544043320374013747072140435452734452641235057135207270355472432635330520641110623526116742174036637771552560457105616166376123746006456414315030574147421636727733716737333664305654
0050225441737453451710000202070274031265011535425476330027667502362231743714544043320374013700202140435452734452367256477135060370355472432635330520641110621110116742174036637731602004457114646166376123746006456414315030762147421636727733703456731064305220
0050225441737453666306302222070274031265011535425476330005277502362231743714544064123505470700202140435452734452367256472072060370355472432635337155256035261110116742174036637731602004056114646166376123746001673733365741762147421636727733703456731056545220
```

All 126 class I symbols are the same in the three hops, and so are both copies of parts A, B and C. Class I decodes to these 126 bits. The CRC (0000101) is right:

```text
010110001101101010011000101011110010011110010111010110010010110001001011010001011010000100110000100110010010001001000001010000
```

And these are the 12 voice frames that go into the codec:

```text
pitch voicing gain   b3   b4  b5  b6  b7  b8
   45       8   19  260    6   8   9   2   7
   53       8   20  128   42   5  12   4   1
  103      17   11  261   11   5   8  13   6
  119      10   10   99   40  25  10  14   0
  118      16   10  161   36  12   3   0   7
   42      27   17  404   46  23   7  13   3
   47      10   16  417   35   8   9   2   5
   42      11   20  393   40   7  14  12   7
   40       0   20  144   12  19  13   1   3
   38       0   25   24  126  18   5   3   4
   36       0   25   14    7  24   0   9   0
   37       8    8  482   34  28   8   0   6
```

Use it to test your own decoder. We wrote a second decoder in Python from this page alone. It got the same numbers as the app for this block and 22 others.

### What came out

This is the 30 seconds of speech the HackRF chip made from that recording, written down and corrected by ear. The block above is from the third line.

| Time | Words |
| --- | --- |
| 0.0 s | Do we have indoor security in the building yet |
| 3.7 s | We’ve got a group of three pris- kids over in grocery |
| 7.1 s | One of them is just tossing bread at people |
| 10.1 s | I told him to stop and he just keeps bringing |
| 12.9 s | and it won’t happen again |
| 14.0 s | So you want to go watch them |
| 15.7 s | He’s about my height |
| 17.2 s | Black hoodie, hood is up |
| 18.3 s | There’s two |
| 19.5 s | He’s over here |
| 21.5 s | (too short to make out) |
| 23.3 s | (no actual words, too short) |
| 24.4 s | I’ve got like 10 million things going on |
| 26.1 s | I’ve got to go talk to Jamie and then I can try and make my way back |
| 28.4 s | (bump) |

## Tests

All but the last row is from two recordings made on 30 December 2026.

| Test | Result |
| --- | --- |
| Blocks found, against our earlier decoder | 106 of 107, plus 90 it had missed |
| Class I bits that differ from it | 0 of 12,084 |
| Class II bits that differ | 100 of 20,352 |
| Class III bits that differ | 249 of 25,286 |
| 65 s with no walkie talking | 0 false hops |
| Recorded hops fed to the real HackRF chip | 262 of 262 read |
| Voice blocks from those hops | 91 of 92 |
| 300 random blocks encoded with the formulas on this page, decoded by the app | 0 wrong bits of 176,400 |

Live walkies through the antenna into the finished app work too, heard on the HackRF.

**Not tested yet:** recordings from other places or other sets of radios.

## Credit

NX Services: matching the patent to real DLR/DTR signals, the details it leaves out, the bit order into AMBE+2, the decoder and the HackRF app.

Others: the format is Motorola’s and the codec is DVSI’s. The codec tables come from [mbelib](https://github.com/szechyjs/mbelib). The rules for clean speech come from [mbelib-neo](https://github.com/arancormonk/mbelib-neo) and [US 5,701,390](https://patents.google.com/patent/US5701390A/en). The app is built on [PortaPack Mayhem](https://github.com/portapack-mayhem/mayhem-firmware).
