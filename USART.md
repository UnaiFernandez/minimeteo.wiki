## Functions

### Init_USART(baud)

* Arguments

   * baud: The baudrate for USART

* Description: This function initializes the USART module, with the *baudrate* given as a parameter. The function by default is configured to handdle 8 bit data with one stop bit.

* Example

```c
Init_USART(115200); //USART initialization with 115200 baudrate
```

### USART_tx(char data)

* Arguments

    * data: The character to transmit

* Description

This function transmits a character to the receiver.

* Example

```c
USART_tx('u'); // Send 'u' character
```

### USART_rx()

* Arguments

    * none

* Description

This function receives data and returns it to a variable.

* Example

```c
char data = USART_rx(); //receive information in data variable
```
### USART_string(char * string)

* Arguments

    * string: The array of characters to send

* Description

Taking a string as an argument, it sends it to the receiver using **USART_tx()** function.

* Example

```c
USART_string("hello world!"); // Sends the entire sting to the receiver.
```