# SAM board

This is a overview of all the info about the SAM board found in the phone itself. All of the info below comes from a single board (the board present in the photos); other revisions of the board may come with other components installed.

The SAM board (Security Access Module) is responsible for reading the cards and verifying them to ensure no fraudulent cards are used.

The board is roughly 115mm in length and 105mm in width

## Top side

The top side is where all the components are, this includes both active and passive components.

# Components

The board features it's own microcontroller, PEROM and ram chips, listed below:

- U2: Atmel AT89LV51, 8-bit CMOS microcontroller
- U3: Atmel AT29LV512, 512-kilobit CMOS Flash memory
- U4: UMC UM62256AM-70LLT, 256-kilobit CMOS Static RAM

The other components are:

- U1: "Intracom" labeled chip, no manufacturer label (but most likely produced by Sharp), with part number D09-000-94
- U5: Onsemi MM74HC00, Quad 2-Input NAND Gate
- U6: Nexperia 74HC08D, Quad 2-input AND gate
- U7: ST V3702I, Micropower dual CMOS voltage comparators
- U8: Nexperia 74HC365D, Hex buffer/line driver; 3-state
- U9: Nexperia 74HC4066D, Quad single-pole single-throw analog switch

## Bottom side

Here we can only find the 5 SAM sockets, socket 1 being populated the only one populated.

# Connectors

The board features 2 ribbon connectors.

1. SAM board <--> Main board
2. SAM board <--> Card reader board

### The SAM board has a directly soldered ribbon and a 90 degree ribbon connector

1. The main board ribbon is soldered directly to the SAM board, the other end being a 2x7 male IDC connector
2. The SAM board features a 90 degree plug for the card reader, it being a 2x5 female IDC connector 


> more info will be added in the future
