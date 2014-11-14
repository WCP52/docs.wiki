### Some basics
1. Max sclk frequency allowed is 200 MHz
2. CPOL = 0
   - the base value of the clock is 0
3. CPHA = 1
   - data is propagated on the rising edge of sclk
   - data is read on the falling edge of sclk
4. CS idles high and is driven low to begin communication
   1. drive CS low
   2. drive sclk high
   3. data is on the line when sclk rises and read when sclk falls

### AD9958's communication protocol
1. First send an 8 bit instruction
   1. Bit 7 determines read/write
      - 1 for read
      - 0 for write
   2. Bits [4:0] determine which address to write to
2. sclk is driven low after the last instruction byte is sent until data is ready to be sent.  On the rising edge after the last instruction byte, AD9958 begins reading data.
3. The next transfer is the information we are sending to the register
   - In AD9958's protocol, we must send a number of bits equal to the size of the register.  So, if the datasheet specifies that the register is 32 bytes, we should send all 32 bytes in this communication.
   - If we fail to send all the bytes that AD9958 is expecting, it will wait for them.  On our next transmission, we may believe that we are sending an instruction byte, but in fact, AD9958 is reading data to the same register as before.
4. Once AD9958 receives all of the necessary bytes, it expects the next transfer to be an instruction byte.

### What we need to do
This project is going to use two DDRS.  One is to send a sweep of frequencies that is sent to the DUT.  The other is used as a reference for phase.  In order to do this, we activate only one channel at a time and send the necessary data.

1. Enable editing of channel 1 only
   1. Send instruction byte = 10000000
   2. Send data = 1000000
2. Enable linear sweep - set bits 32 and 14 in Channel Function register (addr 0x03)
   1. Send instruction byte = 10000011
   2. Send data = 0x804302
3. Set linear sweep  
   - set start points in Channel Frequency Tuning Word 0 (addr 0x04)
   - set end point in Channel Word 1 (addr 0x0A)
   - set Rising Delta Word (addr 0x08) and Falling Delta Word (addr 0x09)
      - df = (RDW/2^32) * SYSCLK (Hz)
   - set Rising Sweep and Falling Sweep Ramp Rate Word (addr 0x07)
      - dt = (RSRR)*(4/SYSCLK)
      - [15:8] for FSRR
      - [7:0] for RSRR
4. Enable editing of channel 0 only
5. Set Channel Frequency Tuning Word (addr 0x04)
   
   

### Controlling the linear sweep
   Done using the profile pins in Function Register 1 at address 0x01, bits [14:12] ... more on this later.
 