Message format:

    16-bit SPI Frames
    ------------------
    Frame 1: Bits 0-7: 0xAA | Bits 8-15: Message length in frames (N)
    Frame 2: Message Type
    Frame 3 - N-1: Data
    Frame N: CRC-16

When one side has no data to send, it repeats the frame 0xAA, 0x00.
Master keeps the channel open until the longer of the two messages is sent.