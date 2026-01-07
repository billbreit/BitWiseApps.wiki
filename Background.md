## Background or Breaking the 640K Barrier ... Again 

As I labored for three decades in the salt mines of American corporate IT ( when there was an American corporate IT ), I was mostly ignored on the subject of using binary logic to improve efficiency and run in a smaller memory footprint. Why bother improving efficiency when the next generation of computers will have blazing 133 MHz CPUs and and fabulous 96 Megabytes of memory ?  Why invest in expensive software when cheap hardware could do the same job, processing customer invoices or whatever it was.  And I have to admit they had a point ... to a point.

The new generation of micro-controllers like the Raspberry Pi Pico take us back to the days of blazing 133 MHz CPUs and  fabulous 96 Megabytes of memory ( except it's 264 Kilobytes this time, not Megabytes, an important difference ).  So, by my reasoning, some of the central design issues of the 1980s may be even more relevant today.

Furthermore, micro-controller technology is unlikely to follow the same trajectory as the machines of the 1980, for the simple reason that 100 watt CPUs are not an option this time.  Most micro-controller systems run well under 1 watt and will remain more or less in the same 'groove' unless there is a fundamental breakthrough in low-power chip technology - possible but not happening any time soon.

Note that using binary logic is not new.  In my early days, I encountered grizzled old assembler programmers ( probably in their mid-40s ) who thought us youngsters very spoiled with our 64K partitions and 'disc' drives.  They were accustomed to working with 4K of memory and punch cards and achieved amazing results considering the tools of the time.  They had to use binary logic techniques in order to accomplish anything.

A very attractive feature of new wave of micro-controllers is they can studied, understood and, on some level, even **liked**.  I remember spirited debates about the merits of 8080 chips versus the 6502, why Motorola was the future of computing versus Intel, and on and on.

We felt much closer to our primitive 33 MHz chips than any modern developer to their multi-GHz marvels.  That feeling seems to be reviving a bit, at least for me.  You say you prefer a glitzy ESP32 to the 'Model T' RP Pico ... I can smell an argument coming !  Actually, the glitzy ESP32 is on my list of future purchases.  We'll see if that bloated 400K of memory really makes a difference !  ;-)

Anyway, that's my current thinking on the subject.  We'll see how it goes.

----

Update Jan 2024: The full-featured Arduino Nano ESP32 boasts a generous 512K of memory, making the it the ideal platform for state-of-the-art IOT projects ... note the shift from 'glitzy and bloated' to 'full-featured and generous'.  Maybe I should have been in marketing.

Actually, it's a challenge to compare the ESP32 to the Pico, they are very different micro-controllers. 
The ESP32 is not even limited to a boasted 512K: it memory maps SRAM into PSRAM extended memory and micropython mem_free reports 8 Megabytes !  I've tested it with megabyte data structures and, as far as I can tell, the 8 Meg of PSRAM is real and usable ( apparently with no lifetime write limit !). The ESP32 is even capable of running RTOS, a small footprint Linux variant, getting into cloud apps that I'm still struggling to understand.  A very different animal.

On the other hand, the Pico PIO mechanism stands out as a 'leveling feature', particularly at one third the price.  On the third hand, the rated pin source current on the ESP32 is 28ma versus 12ma on the Pico, a definite plus. 

Comparisons between the two are complicated - my advice is to use both.                      

     
