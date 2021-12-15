## Functions

### Init_USART(baud)

#### Arguments

* baud: The baudrate for USART

#### Description

This function initializes the USART module, with the *baudrate* given as a parameter.
The function by default is configured to handdle 8 bit data with one stop bit.

#### Example

```c
Init_USART(115200) //USART initialization with 115200 baudrate
```

### USART_tx(char data)

### USART_rx()

### print_USART(char * string)