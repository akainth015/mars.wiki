## Introduction

A number of system services, mainly for input and output, are available for use by your MIPS program. They are described
in the table below.

MIPS register contents are not affected by a system call, except for result registers as specified in the table below.

## How to use SYSCALL system services

Step 1. Load the service number in register $v0.  
Step 2. Load argument values, if any, in $a0, $a1, $a2, or $f12 as specified.  
Step 3. Issue the SYSCALL instruction.  
Step 4. Retrieve return values, if any, from result registers as specified.  
**Example: display the value stored in $t0 on the console**

    li  $v0, 1           # service 1 is print integer
    add $a0, $t0, $zero  # load desired value into argument register $a0, using pseudo-op
    syscall

### Table of Available Services

<table>

<tbody>

<tr>

<th>Service</th>

<th>Code in $v0</th>

<th>Arguments</th>

<th>Result</th>

</tr>

<tr>

<td>print integer</td>

<td>1</td>

<td>$a0 = integer to print</td>

<td> </td>

</tr>

<tr>

<td>print float</td>

<td>2</td>

<td>$f12 = float to print</td>

<td> </td>

</tr>

<tr>

<td>print double</td>

<td>3</td>

<td>$f12 = double to print</td>

<td> </td>

</tr>

<tr>

<td>print string</td>

<td>4</td>

<td>$a0 = address of null-terminated string to print</td>

<td> </td>

</tr>

<tr>

<td>read integer</td>

<td>5</td>

<td> </td>

<td>$v0 contains integer read</td>

</tr>

<tr>

<td>read float</td>

<td>6</td>

<td> </td>

<td>$f0 contains float read</td>

</tr>

<tr>

<td>read double</td>

<td>7</td>

<td> </td>

<td>$f0 contains double read</td>

</tr>

<tr>

<td>read string</td>

<td>8</td>

<td>$a0 = address of input buffer  
$a1 = maximum number of characters to read</td>

<td>See note below table</td>

</tr>

<tr>

<td>sbrk (allocate heap memory)</td>

<td>9</td>

<td>$a0 = number of bytes to allocate</td>

<td>$v0 contains address of allocated memory</td>

</tr>

<tr>

<td>exit (terminate execution)</td>

<td>10</td>

<td> </td>

<td> </td>

</tr>

<tr>

<td>print character</td>

<td>11</td>

<td>$a0 = character to print</td>

<td>See note below table</td>

</tr>

<tr>

<td>read character</td>

<td>12</td>

<td> </td>

<td>$v0 contains character read</td>

</tr>

<tr>

<td>open file</td>

<td>13</td>

<td>$a0 = address of null-terminated string containing filename  
$a1 = flags  
$a2 = mode</td>

<td>$v0 contains file descriptor (negative if error). See note below table</td>

</tr>

<tr>

<td>read from file</td>

<td>14</td>

<td>$a0 = file descriptor  
$a1 = address of input buffer  
$a2 = maximum number of characters to read</td>

<td>$v0 contains number of characters read (0 if end-of-file, negative if error). See note below table</td>

</tr>

<tr>

<td>write to file</td>

<td>15</td>

<td>$a0 = file descriptor  
$a1 = address of output buffer  
$a2 = number of characters to write</td>

<td>$v0 contains number of characters written (negative if error). See note below table</td>

</tr>

<tr>

<td>close file</td>

<td>16</td>

<td>$a0 = file descriptor</td>

<td> </td>

</tr>

<tr>

<td>exit2 (terminate with value)</td>

<td>17</td>

<td>$a0 = termination result</td>

<td>See note below table</td>

</tr>

<tr>

<td colspan="4">Services 1 through 17 are compatible with the SPIM simulator, other than Open File (13) as described in the Notes below the table. Services 30 and higher are exclusive to MARS.</td>

</tr>

<tr>

<td>time (system time)</td>

<td>30</td>

<td> </td>

<td>$a0 = low order 32 bits of system time  
$a1 = high order 32 bits of system time. See note below table</td>

</tr>

<tr>

<td>MIDI out</td>

<td>31</td>

<td>$a0 = pitch (0-127)  
$a1 = duration in milliseconds  
$a2 = instrument (0-127)  
$a3 = volume (0-127)</td>

<td>Generate tone and return immediately. See note below table</td>

</tr>

<tr>

<td>sleep</td>

<td>32</td>

<td>$a0 = the length of time to sleep in milliseconds.</td>

<td>Causes the MARS Java thread to sleep for (at least) the specified number of milliseconds. This timing will not be precise, as the Java implementation will add some overhead.</td>

</tr>

<tr>

<td>MIDI out synchronous</td>

<td>33</td>

<td>$a0 = pitch (0-127)  
$a1 = duration in milliseconds  
$a2 = instrument (0-127)  
$a3 = volume (0-127)</td>

<td>Generate tone and return upon tone completion. See note below table</td>

</tr>

<tr>

<td>print integer in hexadecimal</td>

<td>34</td>

<td>$a0 = integer to print</td>

<td>Displayed value is 8 hexadecimal digits, left-padding with zeroes if necessary.</td>

</tr>

<tr>

<td>print integer in binary</td>

<td>35</td>

<td>$a0 = integer to print</td>

<td>Displayed value is 32 bits, left-padding with zeroes if necessary.</td>

</tr>

<tr>

<td>print integer as unsigned</td>

<td>36</td>

<td>$a0 = integer to print</td>

<td>Displayed as unsigned decimal value.</td>

</tr>

<tr>

<td>(not used)</td>

<td>37-39</td>

<td> </td>

<td> </td>

</tr>

<tr>

<td>set seed</td>

<td>40</td>

<td>$a0 = i.d. of pseudorandom number generator (any int).  
$a1 = seed for corresponding pseudorandom number generator.</td>

<td>No values are returned. Sets the seed of the corresponding underlying Java pseudorandom number generator (). See note below table</td>

</tr>

<tr>

<td>random int</td>

<td>41</td>

<td>$a0 = i.d. of pseudorandom number generator (any int).</td>

<td>$a0 contains the next pseudorandom, uniformly distributed int value from this random number generator's sequence. See note below table</td>

</tr>

<tr>

<td>random int range</td>

<td>42</td>

<td>$a0 = i.d. of pseudorandom number generator (any int).  
$a1 = upper bound of range of returned values.</td>

<td>$a0 contains pseudorandom, uniformly distributed int value in the range 0 <= [int] < [upper bound], drawn from this random number generator's sequence. See note below table</td>

</tr>

<tr>

<td>random float</td>

<td>43</td>

<td>$a0 = i.d. of pseudorandom number generator (any int).</td>

<td>$f0 contains the next pseudorandom, uniformly distributed float value in the range 0.0 <= f < 1.0 from this random number generator's sequence. See note below table</td>

</tr>

<tr>

<td>random double</td>

<td>44</td>

<td>$a0 = i.d. of pseudorandom number generator (any int).</td>

<td>$f0 contains the next pseudorandom, uniformly distributed double value in the range 0.0 <= f < 1.0 from this random number generator's sequence. See note below table</td>

</tr>

<tr>

<td>(not used)</td>

<td>45-49</td>

<td> </td>

<td> </td>

</tr>

<tr>

<td>ConfirmDialog</td>

<td>50</td>

<td>$a0 = address of null-terminated string that is the message to user</td>

<td>$a0 contains value of user-chosen option  
0: Yes  
1: No  
2: Cancel</td>

</tr>

<tr>

<td>InputDialogInt</td>

<td>51</td>

<td>$a0 = address of null-terminated string that is the message to user</td>

<td>$a0 contains int read  
$a1 contains status value  
0: OK status  
-1: input data cannot be correctly parsed  
-2: Cancel was chosen  
-3: OK was chosen but no data had been input into field</td>

</tr>

<tr>

<td>InputDialogFloat</td>

<td>52</td>

<td>$a0 = address of null-terminated string that is the message to user</td>

<td>$f0 contains float read  
$a1 contains status value  
0: OK status  
-1: input data cannot be correctly parsed  
-2: Cancel was chosen  
-3: OK was chosen but no data had been input into field</td>

</tr>

<tr>

<td>InputDialogDouble</td>

<td>53</td>

<td>$a0 = address of null-terminated string that is the message to user</td>

<td>$f0 contains double read  
$a1 contains status value  
0: OK status  
-1: input data cannot be correctly parsed  
-2: Cancel was chosen  
-3: OK was chosen but no data had been input into field</td>

</tr>

<tr>

<td>InputDialogString</td>

<td>54</td>

<td>$a0 = address of null-terminated string that is the message to user  
$a1 = address of input buffer  
$a2 = maximum number of characters to read</td>

<td>See Service 8 note below table  
$a1 contains status value  
0: OK status. Buffer contains the input string.  
-2: Cancel was chosen. No change to buffer.  
-3: OK was chosen but no data had been input into field. No change to buffer.  
-4: length of the input string exceeded the specified maximum. Buffer contains the maximum allowable input string plus a terminating null.</td>

</tr>

<tr>

<td>MessageDialog</td>

<td>55</td>

<td>$a0 = address of null-terminated string that is the message to user  
$a1 = the type of message to be displayed:  
0: error message, indicated by Error icon  
1: information message, indicated by Information icon  
2: warning message, indicated by Warning icon  
3: question message, indicated by Question icon  
other: plain message (no icon displayed)</td>

<td>N/A</td>

</tr>

<tr>

<td>MessageDialogInt</td>

<td>56</td>

<td>$a0 = address of null-terminated string that is an information-type message to user  
$a1 = int value to display in string form after the first string</td>

<td>N/A</td>

</tr>

<tr>

<td>MessageDialogFloat</td>

<td>57</td>

<td>$a0 = address of null-terminated string that is an information-type message to user  
$f12 = float value to display in string form after the first string</td>

<td>N/A</td>

</tr>

<tr>

<td>MessageDialogDouble</td>

<td>58</td>

<td>$a0 = address of null-terminated string that is an information-type message to user  
$f12 = double value to display in string form after the first string</td>

<td>N/A</td>

</tr>

<tr>

<td>MessageDialogString</td>

<td>59</td>

<td>$a0 = address of null-terminated string that is an information-type message to user  
$a1 = address of null-terminated string to display after the first string</td>

<td>N/A</td>

</tr>

</tbody>

</table>

**NOTES: Services numbered 30 and higher are not provided by SPIM**  
**Service 8** - Follows semantics of UNIX 'fgets'. For specified length n, string can be no longer than n-1\. If less
than that, adds newline to end. In either case, then pads with null byte If n = 1, input is ignored and null byte placed
at buffer address. If n < 1, input is ignored and nothing is written to the buffer.  
**Service 11** - Prints ASCII character corresponding to content of low-order byte.  
**Service 13** - MARS implements three flag values: 0 for read-only, 1 for write-only with create, and 9 for write-only
with create and append. It ignores mode. The returned file descriptor will be negative if the operation failed. The
underlying file I/O implementation uses `java.io.FileInputStream.read()` to read and `java.io.FileOutputStream.write()`
to write. MARS maintains file descriptors internally and allocates them starting with 3\. File descriptors 0, 1 and 2
are always open for: reading from standard input, writing to standard output, and writing to standard error,
respectively (new in release 4.3).  
**Services 13,14,15** - In MARS 3.7, the result register was changed to $v0 for SPIM compatibility. It was previously
$a0 as erroneously printed in Appendix B of _Computer Organization and Design,_.  
**Service 17** - If the MIPS program is run under control of the MARS graphical interface (GUI), the exit code in $a0 is
ignored.  
**Service 30** - System time comes from `java.util.Date.getTime()` as milliseconds since 1 January 1970.  
**Services 31,33** - Simulate MIDI output through sound card. Details below.  
**Services 40-44** use underlying Java pseudorandom number generators provided by the `java.util.Random` class. Each
stream (identified by $a0 contents) is modeled by a different `Random` object. There are no default seed values, so use
the Set Seed service (40) if replicated random sequences are desired.

* * *

### Example of File I/O

The sample MIPS program below will open a new file for writing, write text to it from a memory buffer, then close it.
The file will be created in the directory in which MARS was run.

    # Sample MIPS program that writes to a new file.
    #   by Kenneth Vollmar and Pete Sanderson
    
    .data
    fout:   .asciiz "testout.txt"      # filename for output
    buffer: .asciiz "The quick brown fox jumps over the lazy dog."
    .text
        ###############################################################
        # Open (for writing) a file that does not exist
        li   $v0, 13       # system call for open file
        la   $a0, fout     # output file name
        li   $a1, 1        # Open for writing (flags are 0: read, 1: write)
        li   $a2, 0        # mode is ignored
        syscall            # open a file (file descriptor returned in $v0)
        move $s6, $v0      # save the file descriptor 
        ###############################################################
        # Write to file just opened
        li   $v0, 15       # system call for write to file
        move $a0, $s6      # file descriptor 
        la   $a1, buffer   # address of buffer from which to write
        li   $a2, 44       # hardcoded buffer length
        syscall            # write to file
        ###############################################################
        # Close the file 
        li   $v0, 16       # system call for close file
        move $a0, $s6      # file descriptor to close
        syscall            # close file
        ###############################################################

* * *

### Using SYSCALL system services 31 and 33: MIDI output

These system services are unique to MARS, and provide a means of producing sound. MIDI output is simulated by your
system sound card, and the simulation is provided by the `javax.sound.midi` package.

Service 31 will generate the tone then immediately return. Service 33 will generate the tone then sleep for the tone's
duration before returning. Thus it essentially combines services 31 and 32.

This service requires four parameters as follows:

<table>

<tbody>

<tr>

<td>

### pitch ($a0)

* Accepts a positive byte value (0-127) that denotes a pitch as it would be represented in MIDI*   Each number is one
  semitone / half-step in the chromatic scale.*   0 represents a very low C and 127 represents a very high G (a standard
  88 key piano begins at 9-A and ends at 108-C).*   If the parameter value is outside this range, it applies a default
  value 60 which is the same as middle C on a piano.*   From middle C, all other pitches in the octave are as follows:

<table>

<tbody>

<tr>

<td>*   61 = C# or Db*   62 = D*   63 = D# or Eb*   64 = E or Fb</td>

<td>*   65 = E# or F*   66 = F# or Gb*   67 = G*   68 = G# or Ab</td>

<td>*   69 = A*   70 = A# or Bb*   71 = B or Cb*   72 = B# or C</td>

</tr>

</tbody>

</table>

* To produce these pitches in other octaves, add or subtract multiples of 12.

</td>

</tr>

<tr>

<td>

### duration in milliseconds ($a1)

* Accepts a positive integer value that is the length of the tone in milliseconds.*   If the parameter value is
  negative, it applies a default value of one second (1000 milliseconds).

</td>

</tr>

<tr>

<td>

### instrument ($a2)

* Accepts a positive byte value (0-127) that denotes the General MIDI "patch" used to play the tone.*   If the parameter
  is outside this range, it applies a default value 0 which is an _Acoustic Grand Piano_.*   General MIDI standardizes
  the number associated with each possible instrument (often referred to as _program change_ numbers), however it does
  not determine how the tone will sound. This is determined by the synthesizer that is producing the sound. Thus, a _
  Tuba_ (patch 58) on one computer may sound different from that same patch on another computer.*   The 128 available
  patches are divided into instrument families of 8:

<table>

<tbody>

<tr>

<td>0-7</td>

<td>Piano</td>

<td>64-71</td>

<td>Reed</td>

</tr>

<tr>

<td>8-15</td>

<td>Chromatic Percussion</td>

<td>72-79</td>

<td>Pipe</td>

</tr>

<tr>

<td>16-23</td>

<td>Organ</td>

<td>80-87</td>

<td>Synth Lead</td>

</tr>

<tr>

<td>24-31</td>

<td>Guitar</td>

<td>88-95</td>

<td>Synth Pad</td>

</tr>

<tr>

<td>32-39</td>

<td>Bass</td>

<td>96-103</td>

<td>Synth Effects</td>

</tr>

<tr>

<td>40-47</td>

<td >Strings</td>

<td >104-111</td>

<td>Ethnic</td>

</tr>

<tr>

<td >48-55</td>

<td >Ensemble</td>

<td >112-119</td>

<td>Percussion</td>

</tr>

<tr>

<td >56-63</td>

<td >Brass</td>

<td >120-127</td>

<td>Sound Effects</td>

</tr>

</tbody>

</table>

* Note that outside of Java, General MIDI usually refers to patches 1-128. When referring to a list of General MIDI
  patches, 1 must be subtracted to play the correct patch. For a full list of General MIDI instruments,
  see [www.midi.org/about-midi/gm/gm1sound.shtml](http://www.midi.org/). The General MIDI channel 10 percussion key map
  is not relevant to the toneGenerator method because it always defaults to MIDI channel 1.

</td>

</tr>

<tr>

<td>

### volume ($a3)

* Accepts a positive byte value (0-127) where 127 is the loudest and 0 is silent. This value denotes MIDI velocity which
  refers to the initial attack of the tone.*   If the parameter value is outside this range, it applies a default value
  100.*   MIDI velocity measures how hard a _note on_ (or _note off_) message is played, perhaps on a MIDI controller
  like a keyboard. Most MIDI synthesizers will translate this into volume on a logarithmic scale in which the difference
  in amplitude decreases as the velocity value increases.*   Note that velocity value on more sophisticated synthesizers
  can also affect the timbre of the tone (as most instruments sound different when they are played louder or softer)
  .</td>

</tr>

</tbody>

</table>

System service 31 was developed and documented by Otterbein student Tony Brock in July 2007.
