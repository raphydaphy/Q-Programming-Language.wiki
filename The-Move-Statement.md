Much like Assembly, Q lets you change individual values stored in the CPU registers right within the Q syntax. Unlike languages such as C, you do not have to use impractical or obscure mechanisms such as

    __asm__ __volatile__ ("mov eax ebx");

Instead, Q lets you do perform that same action of copying the value stored in the eax register into the ebx register using a much easier to read and understand syntax like demonstrated below

    move value "register eax" into "register ebx";

Although an understanding of how registers work is obviously still required to use the <code>move</code> statement, this method of changing values in registers is a lot easier than in other languages such as C, or even Assembly depending how you look at it.