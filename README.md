LoneRISC is a RISC instruction set architecture<br/>
It also called lonely-RISC<br/>
<br/>
It supports：<br/>
little endian 32bits or 32/64bits implementation<br/>
instruction pipeline with configurable levels<br/>
in-order or out-of-order execution implementation<br/>
float-point extension and vectorized extension<br/>
SIMD instructions with 2-16 parallel operations<br/>
implementation defined extensible instructions<br/>
clusters of cores up to 256 * 64K in max<br/>
up to 3 levels coherency cache structure<br/>
optional tightly coupled memory support<br/>
built-in cluster and system spinlock<br/>
optional MPU with protected memory space<br/>
optional APU with virtual address translation<br/>
32bits VA translate to PA with 1-2 levels<br/>
32bits VA mapped to 37bits PA in maximum<br/>
41bits VA translate to PA with 1-3 levels<br/>
41bits VA mapped to 51bits PA in maximum<br/>
low power waiting mode as system barrier<br/>
hypervisor mode virtual machine support<br/>
2nd stage VA translation in hypervisor<br/>
secure monitor and trust zone<br/>
