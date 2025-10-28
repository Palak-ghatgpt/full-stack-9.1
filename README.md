#include <reg51.h>           // SFR definitions for 8051 family  :contentReference[oaicite:1]{index=1}

sbit LED = P1^0;             // Define bit P1.0 as LED

void delay(void)
{
    unsigned int i, j;
    for (i = 0; i < 500; i++)     // Adjust these counts to suit your clock speed
    {
        for (j = 0; j < 300; j++)
        {
            /* do nothing – simple software delay */
        }
    }
}

void main(void)
{
    P1 = 0xFF;               // Set all P1 pins to high (assuming internal pull-ups)  
                             // Setting to 1 prepares for output (for most 8051 ports)  :contentReference[oaicite:2]{index=2}
    LED = 1;                 // Ensure LED is off initially (if active-low)  

    while (1)
    {
        LED = 0;             // Turn LED ON  (assuming active-low connection)
        delay();
        LED = 1;             // Turn LED OFF
        delay();
    }
}
