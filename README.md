# FPGA-Audio-codec-WM8731
FPGA-based audio codec implementation using VHDL, the Altera DE2-115 development board, and the WM8731 audio codec. Includes I2C configuration and digital audio interfacing.
I have worked on a group project that included sending audio through codec after the audio is being processed in multiple blocks it  takes the audio samples and plays it on speaker.
The processing blocks read 24-bit left and right samples from the codec's ADC and send processed samples back to its DAC. Everything in the FPGA runs on 65MHz clock.
Features
1. Codec as audio master 
2. 24-bit samples at 48khz for input into ADC and splitting it in left right samples for other blocks (24-bit each) and gathering those samples at the end and merging them back to 48-bit frame sequence at output.
3. One clock domain that is 65Mhz.
4. It contains one top block that is audio_interface that consists of blocks
   ->I2C config
   ->Audio r_x
   ->Audio t_x
   ->PLL bock


