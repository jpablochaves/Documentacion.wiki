## Ejemplos y uso de Grep en Linux

grep, egrep, fgrep, rgrep - print lines matching a pattern

DESCRIPTION
<br>
grep searches the named input FILEs for lines containing a match to the given PATTERN.  If no files are specified, or if the file “-” is given, grep searches standard input.  By default, grep prints the matching lines.
<br>
In addition, the variant programs egrep, fgrep and rgrep are the same as grep -E, grep -F, and grep -r, respectively.  These variants are deprecated, but are provided for backward compatibility.

***

**Búsquedas recursivas en archivos**

grep -rnw '/path/to/somewhere/' -e 'pattern'
<br>
<br>
-r or -R is recursive
<br>
-n is line number 
<br>
-w stands for match the whole word.
<br>
-l (lower-case L) can be added to just give the file name of matching files.
<br>
Along with these, --exclude, --include, --exclude-dir or --include-dir flags could be used for efficient searching:

This will only search through those files which have .c or .h extensions:
<br>
grep --include=\*.{c,h} -rnw '/path/to/somewhere/' -e "pattern"
<br>
<br>
This will exclude searching all the files ending with .o extension:
<br>
grep --exclude=*.o -rnw '/path/to/somewhere/' -e "pattern"
<br>
<br>
Just like exclude files, it's possible to exclude/include directories through --exclude-dir and --include-dir parameter. For example, this will exclude the dirs dir1/, dir2/ and all of them matching *.dst/:
<br>
grep --exclude-dir={dir1,dir2,*.dst} -rnw '/path/to/somewhere/' -e "pattern"

