Overview
-----
The comsync pulse generator relies on the capture/compare and waveform generation features available in the XMEGA microcontroller.

The main timing base is provided by a 32-bit timer (MASTER) consisting of two cascaded 16-bit "type 0" counters. By using a 32-bit counter running at 32MHz with no prescaling, an output period up to 134 seconds is possible with 31ns (1 clock cycle) resolution.

The XMEGA's "type 0" timers each have four compare channels. MASTER Compare Channel A is used for the master clock, and CCB-CCD are used for the three slave clocks. Each clock output also has an additional hardware timer that is configured for one-shot pulse output, named CLOCK0-CLOCK3. A pulse is sent out on a clock's pin when its CNT value reaches its stored CCA value. When MASTER's count value reaches the stored compare value CCn, a hardware interrupt triggers a pulse on CLOCKn.

By making use of the XMEGA's event system, prioritized hardware interrupts, and direct memory access controller, no software instructions are required once the timers are initialized. This allows for deterministic operation where accuracy and jitter are dependent only on the microcontroller's clock source.

Period
-----
The period of the pulse output is equal to the period of the 32-bit MASTER timer.

Delay / Tau
-----
The "tau," or time between leading edge of the master pulse and the leading edge of the slave pulse, is set by the compare values of MASTER  (CCA-CCD). CCA is used to trigger the master pulse (CLOCK0) and is always set equal to the period of MASTER.

Pulse Width
-----
The pulse width of each clock output is determined by the configuration of the one-shot pulse generators CLOCK0-CLOCK3. During configuration, CLOCKn.PER is set to CLOCKn.CCA - 1, so that the counter will operate continuously but never generate any output. When MASTER CCn generates an interrupt, the DMA copies CLOCKn.CCA to CLOCKn.CNT, which triggers a pulse immediately.  Pulse width is then equal to 0xFFFF - CLOCKn.CCA. See [AVR Timer-based One Shot Explained](https://wp.josh.com/2015/03/12/avr-timer-based-one-shot-explained/) for a more detailed explanation.