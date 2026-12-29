![Ali Hasanzade · Embedded Software Engineering](assets/profile-banner.svg)

I write C++ and study how design choices affect memory use and execution time. My main interest is embedded software, especially the point where a line of code becomes a signal you can measure.

## Selected work

### [Emergency dispatch queue](https://github.com/ALi-Hasanzadeh/VSA-son/tree/main/Variant-A)

How much does the choice of queue matter when dispatchers also need to look up past requests?

I compared two C++17 implementations using **100,000 simulated requests** and 1,000 history lookups. A max heap with a hash table completed the workload in **22.6 ms**, compared with **478.8 ms** for a sorted array with linear search. The sorted array was faster at removing the highest-priority request because it kept that request at the end.

[View C++ source](https://github.com/ALi-Hasanzadeh/VSA-son/blob/main/Variant-A/variant_a.cpp) · [See tests and measurements](https://github.com/ALi-Hasanzadeh/VSA-son/blob/main/Variant-A/README.md)

### [Data structures and algorithms](https://github.com/ALi-Hasanzadeh/VSA-son)

My C++ exercises include a [playlist built with a linked list](https://github.com/ALi-Hasanzadeh/VSA-son/blob/main/VSA-LAB2/task1_playlist.cpp), an [undo stack](https://github.com/ALi-Hasanzadeh/VSA-son/blob/main/VSA-LAB2/task2_undostack.cpp) and a [print queue](https://github.com/ALi-Hasanzadeh/VSA-son/blob/main/VSA-LAB2/task3_printqueue.cpp).

## A byte on the wire

Here’s what the first letter of my name looks like on a UART line. The transmitter sends the eight bits of `A` least significant bit first, between a low start bit and a high stop bit.

![UART 8N1 frame for A, hexadecimal 41. Data bits in transmission order are 1 0 0 0 0 0 1 0.](assets/embedded-signal-flow.svg)
