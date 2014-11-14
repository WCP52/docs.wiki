### Some basics
1 Max sclk frequency allowed is 200 MHz
2 CPOL = 0
   - the base value of the clock is 0
3 CPHA = 1
   - data is propagated on the rising edge of sclk
   - data is read on the falling edge of sclk

4 CS idles high and is driven low to begin communication
   1 drive CS low
   2 drive sclk high
   3 data is on the line when sclk rises and read when sclk falls
 