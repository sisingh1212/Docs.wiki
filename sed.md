SED

                                               print

*************************************************************************************

 

Printing selected lines

1.       Print lines as cat

Sed –n ‘p’ file.txt

2.       Print the line based on number

Sed –n ‘1 p’ file.txt

3.       Print  matching line number to end of file

Sed –n ‘2,$ p’ line.txt

4.       Print matching line pattern to end of file

Sed –n ‘/Jane/,$ p’ file.txt

5.       Print one matching pattern to another matched pattern

Sed –n ‘/Jane/,/mike/ p’ file.txt

6.       Print odd lines

Sed –n ‘1~3 p’ file.txt

7.       Print next two lines after matching pattern

Sed –n ‘/Jane/, +2 p’  file.tx

 

                                               DELETE

*************************************************************************************

 

Deleting selected lines

1.       Delete all line in a file

Sed ‘d’ lines.txt

2.       Delete only the second line

Sed ‘2 d’ lines.ttxtx

3.       Delete  lines 1 through 4

Sed ‘1,4’ lines.txt

4.       Delete only odd number of files

Sed ‘1~2’ files.txt

5.       Delete all the empty file

Sed ‘/^$/ d’ file.txt

 

 

 

                                               WRITE TO OUTPUT FILE

*************************************************************************************

 

Writing output  of sed to a file

JUST KEEP IN MIND THAT IT works THE SAME WAY AS THE  PRINT SED COMMAND JUST YOU HAVE TO REPLACE THE P WITH “W OUTPUTFILE.TXT)

1.       sed -n  '/haproxy/,+2 w output.txt' test12.txt

2.       sed -n  '/haproxy/,$ w output.txt' test12.txt

 

 

                                               SUBSTITUE

*************************************************************************************

1.       sed 's/colord/bootambar/' test12.txt

2.       sed '/sbin/s/sbin/bootambar/' test12.txt

3.       Global flag

sed '/sbin/s/sbin/bootambar/g' test12.txt

4.       Second occurance of  bin :

sed -n 's/bin/bootambar/2p' test12.txt

5.       sed -n 's/sbin/changekiya/w outputtt.txt' test12.txt