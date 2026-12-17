# Whack-a-Mole Reaction Game (STM32F429, bare-metal C)

A reaction game written in bare-metal C at register level (no HAL). A "mole" lights one of four LEDs at random, and the player must press the matching push-button before it moves. Score, elapsed time and misses are shown on an ILI9341 LCD driven over SPI5, with a splash screen and hit/miss feedback.

Built for the Digital Systems course at IIT Jodhpur by a team of four.

## Features

- **Interrupt-driven input:** four push-buttons are routed through SYSCFG to EXTI lines (falling edge) and handled by three NVIC interrupt vectors (`EXTI0`, `EXTI4`, `EXTI9_5`).
- **Hardware timer delays:** `timer2_delay_ms()` uses TIM2 as a millisecond delay. The mole also moves on its own every 1.5 s if no button is pressed.
- **Random mole position:** an XOR-shift pseudo-random generator, seeded with the TIM2 counter value on each round, chooses the next LED.
- **LCD display over SPI5:** a software-written ILI9341 driver (initialisation sequence, address window, filled rectangles and circles) draws the play field with four mole holes, a score/time/misses bar and a splash screen.
- **Custom font:** a 5x7 bitmap font (uppercase letters, digits and punctuation) with adjustable scale.
- **Feedback:** a green border flash and a "+1" popup on a hit, and a red indicator on a miss.

## How to play

1. After the splash screen, one of the four LEDs lights and the matching mole pops up on the LCD.
2. Press the button next to that LED. A correct press adds one point and moves the mole.
3. A wrong press counts as a miss. If you do nothing, the mole moves after 1.5 s.

## Hardware

- STM32F429 board (code written for the STM32F429ZI)
- ILI9341 LCD (320 x 240) on SPI5
- 4 LEDs and 4 push-buttons (buttons use the internal pull-ups and are active low)

### Pin map

| Mole | LED | Button |
|---|---|---|
| 0 (top-left) | PB5 | PE0 |
| 1 (top-right) | PB9 | PB8 |
| 2 (bottom-left) | PB7 | PB4 |
| 3 (bottom-right) | PE1 | PB6 |

| LCD signal | Pin |
|---|---|
| SCK (SPI5) | PF7 (AF5) |
| MOSI (SPI5) | PF9 (AF5) |
| CS | PC2 |
| DC / RS | PD13 |
| RST | PD12 |

MISO is not used, since the LCD is write-only.

## How it works

| Part | Implementation |
|---|---|
| Button input | GPIO inputs with pull-ups, mapped with `SYSCFG->EXTICR`, falling-edge triggers in `EXTI->FTSR`, handlers `EXTI0_IRQHandler`, `EXTI4_IRQHandler`, `EXTI9_5_IRQHandler` |
| Hit check | `check_hit(pressed_led)` compares the pressed button with `active_led`, updates score or misses, then calls `light_random_led()` |
| Timing | TIM2 with prescaler 16000-1 (1 ms tick at 16 MHz) used in a polling delay |
| Random numbers | XOR-shift generator, with `TIM2->CNT` mixed into the seed each round |
| LCD driver | SPI5 master (fPCLK/4, 8-bit, software chip select), chip-select, data/command and reset lines on GPIO |
| Drawing | `lcd_draw_rect`, `lcd_draw_circle_filled`, `lcd_draw_char` / `lcd_draw_string` / `lcd_draw_number` |
| Screens | `lcd_splash()`, `lcd_draw_playfield()` (four holes, active one shows the mole), `lcd_update_hud()` (score, time, misses) |

The game logic (LED selection, hit check, random generator, interrupt handlers) is kept separate from the display code, which was added afterwards.

## Build and run

1. Create a project for the STM32F429 in Keil MDK (or STM32CubeIDE) with the CMSIS device headers and startup file. No HAL is used.
2. Add `main.c`, build and flash.
3. Wire the LEDs, buttons and LCD as in the tables above.

The code does not set up the PLL, so the MCU runs from the default internal 16 MHz oscillator, which the TIM2 prescaler assumes.

## Known limitations

- **Shared timer.** `timer2_delay_ms()` is used by both the main loop and the button interrupt handlers, so a button press during the 1.5 s wait can disturb the automatic mole movement timing.
- **Drawing inside interrupts.** LCD updates are called from the button interrupt handlers, and the display is drawn rectangle by rectangle over SPI, so a hit takes noticeable time to render. Moving the drawing into the main loop would be cleaner.
- **Elapsed time** on the display updates once per 1.5 s cycle, not continuously.
- **No debouncing** beyond the screen redraw time.
- **Splash text.** The splash screen says "press any button" but it advances automatically after 2 s.

## Possible improvements

- Use a separate timer for game timing and keep TIM2 for delays only.
- Set a flag in the interrupt handlers and draw the LCD from the main loop.
- Add a timed round with a final score screen and a high score.
- Redraw only the changed regions of the screen to speed up updates.
