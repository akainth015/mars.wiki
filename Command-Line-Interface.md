MARS can be run from a command interpreter to assemble and execute a MIPS program in a batch fashion. The format for running MARS from a command line is:

    java -jar mars.jar [options] program.asm [more files...] [ pa arg1 [more args...]]

Items in _[ ]_ are optional. Valid options (not case-sensitive, separated by spaces) are:

<table>

<tbody>

<tr>

<th>Option</th>

<th>Description</th>

<th>Since</th>

</tr>

<tr>

<td><code>a</code></td>

<td>assemble only, do not simulate</td>

<td>1.0</td>

</tr>

<tr>

<td><code>ae n</code></td>

<td>terminate MARS with integer exit code n if assembly error occurs</td>

<td>4.1</td>

</tr>

<tr>

<td><code>ascii</code></td>

<td>display memory or register contents interpreted as ASCII codes. (alternatives are <code>dec</code> and <code>hex</code>)</td>

<td>4.1</td>

</tr>

<tr>

<td><code>b</code></td>

<td>brief - do not display register/memory address along with contents</td>

<td>2.2</td>

</tr>

<tr>

<td><code>d</code></td>

<td>display MARS debugging statements (of interest mainly to MARS developer)</td>

<td>1.0</td>

</tr>

<tr>

<td><code>db</code></td>

<td>MIPS delayed branching is enabled.</td>

<td>3.3</td>

</tr>

<tr>

<td><code>dec</code></td>

<td>display memory or register contents in decimal. (alternatives are <code>ascii</code> and <code>hex</code>)</td>

<td>2.2</td>

</tr>

<tr>

<td    ><code>dump</code></td>

<td>dump memory contents to file. Option has 3 arguments, e.g. <code>dump &lt;segment&gt; &lt;format&gt; &lt;file&gt;</code>. Current supported segments are <code>.text</code> and <code>.data</code>. Also supports an address range (see m-n below). Current supported dump formats are <code>Binary</code>, <code>HexText</code>, <code>BinaryText</code>, <code>AsciiText</code>. See examples below.</td>

<td>3.4</td>

</tr>

<tr>

<td    ><code>hex</code></td>

<td>display memory or register contents in hexadecimal - this is the default. (alternatives are <code>ascii</code> and <code>dec</code>)</td>

<td>2.2</td>

</tr>

<tr>

<td    ><code>h</code></td>

<td>display this help. Use this option by itself and with no filename.</td>

<td>1.0</td>

</tr>

<tr>

<td    ><code>ic</code></td>

<td>display instruction count; the number of MIPS basic instructions 'executed'</td>

<td>4.3</td>

</tr>

<tr>

<td    ><code>mc</code></td>

<td>set memory configuration. Option has 1 argument, e.g. <code>mc &lt;config&gt;</code>. Argument <code>&lt;config&gt;</code> is case-sensitive and its possible values are <code>Default</code> for the default 32-bit address space, <code>CompactDataAtZero</code> for a 32KB address space with data segment at address 0, or <code>CompactTextAtZero</code> for a 32KB address space with text segment at address 0.</td>

<td>3.7</td>

</tr>

<tr>

<td    ><code>me</code></td>

<td>display MARS messages to standard err instead of standard out. Allows you to separate MARS messages from MIPS program output using redirection.</td>

<td>4.3</td>

</tr>

<tr>

<td    ><code>nc</code></td>

<td>copyright notice will not be displayed. Useful if redirecting or piping program output.</td>

<td>3.5</td>

</tr>

<tr>

<td    ><code>np</code></td>

<td>pseudo-instructions or extended instruction formats are not permitted.</td>

<td>3.0</td>

</tr>

<tr>

<td    ><code>p</code></td>

<td>project option - will assemble the specified file and all other assembly files (*.asm; *.s) in its directory.</td>

<td>3.1</td>

</tr>

<tr>

<td    ><code>se n</code></td>

<td>terminate MARS with exit code n if simulate (run) error occurs</td>

<td>4.1</td>

</tr>

<tr>

<td    ><code>sm</code></td>

<td>start execution at statement having global label 'main' if defined</td>

<td>3.8</td>

</tr>

<tr>

<td    ><code>smc</code></td>

<td>Self Modifying Code - Program can write and execute in either text or data segment</td>

<td>4.4</td>

</tr>

<tr>

<td    ><code>we</code></td>

<td>assembler warnings will be considered errors.</td>

<td>3.5</td>

</tr>

<tr>

<td    >n</td>

<td>where n is an integer maximum count of execution steps to simulate. If 0, negative or not specified, there is no maximum.</td>

<td>1.0</td>

</tr>

<tr>

<td    ><code>$reg</code></td>

<td>where reg is number or name (e.g. 5, t3, f10) of register whose content to display at end of run. Even-numbered float register displays both float and double. Option may be repeated. NOTE: Depending on your command shell, you may need to escape the $, e.g. <code>\$t3</code></td>

<td>2.2</td>

</tr>

<tr>

<td    >reg name</td>

<td>where reg name is the name (e.g. t3, f10) of register whose content to display at end of run. Even-numbered float register displays both float and double. Option may be repeated. $ not required.</td>

<td>2.2</td>

</tr>

<tr>

<td    >m-n</td>

<td>memory address range from m to n whose contents to display at end of run. m and n may be decimal or hexadecimal (starts with <code>0x</code>), m <= n, both must be on word boundary. Option may be repeated.</td>

<td>2.2</td>

</tr>

<tr>

<td    ><code>pa</code></td>

<td>program arguments - all remaining space-separated items are argument values provided to the MIPS program via $a0 (argc - argument count) and $a1 (argv - address of array containing pointers to null-terminated argument strings). The count is also at the top of the runtime stack ($sp), followed by the array.This option and its arguments must be the last items in the command!</td>

<td>3.5</td>

</tr>

</tbody>

</table>

**Example:** `java -jar mars.jar h`  
Displays command options and explanations.

**Example:** `java -jar mars.jar $s0 $s1 0x10010000-0x10010010 fibonacci.asm`  
Assemble and run `fibonacci.asm`. At the end of the run, display the contents of registers `$s0` and `$s1`, and the contents of memory locations 0x10010000 through 0x10010010\. The contents are displayed in hexadecimal format.

**Example:** `java -jar mars.jar a fibonacci.asm`  
Assemble `fibonacci.asm`. Does not attempt to run the program, and the assembled code is not saved.

**Example:** `java -jar mars.jar 100000 infinite.asm`  
Assemble and run `infinite.asm` for a maximum of 100,000 execution steps.

**Example:** `java -jar mars.jar p major.asm`  
Assemble `major.asm` and all other files in the same directory, link the assembled code, and run starting with the first instruction in `major.asm`.

**Example:** `java -jar mars.jar major.asm minor.asm sub.asm`  
Assemble and link `major.asm`, `minor.asm` and `sub.asm`. If successful, execution will begin with the first instruction in `major.asm`.

**Example:** `java -jar mars.jar a dump .text HexText hexcode.txt fibonacci.asm`  
Assemble `fibonacci.asm` without simulating (note use of 'a' option). At end of assembly, dump the text segment (machine code) to file `hexcode.txt` in hexadecimal text format with one instruction per line.

**Example:** `java -jar mars.jar dump 0x10010000-0x10010020 HexText hexcode.txt fibonacci.asm`  
Assemble and simulate `fibonacci.asm`. At end of simulation, dump the contents of addresses 0x1001000 to 0x10010020 to file `hexdata.txt` in hexadecimal text format with one word per line.

**Example:** `java -jar mars.jar t0 process.asm pa counter 10`  
Assemble and run `process.asm` with two program argument values, "counter" and "10". It may retrieve the argument count (2) from `$a0`, and the address of an array containing pointers to the strings "count" and "10", from `$a1`. At the end of the run, display the contents of register `$t0`.

The ability to run MARS from the command line is useful if you want to develop scripts (macros) to exercise a given MIPS program under multiple scenarios or if you want to run a number of different MIPS programs such as for grading purposes.
