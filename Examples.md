### Basic interaction

	$ source bashlets library/interact
	$ bash$$ interact say_hello
	
	Hello, this is bashlets 1.0 speaking!


### Data types: generating a random printable string of arbitrary length

	$ source bashlets datatype/string

	$ echo $(bash$$ string generate_random 32)
	6J-%.v(M)`N_de&2fvdVd;yy R;FRt=[

### Data types: generating and validating UUIDs

	$ source bashlets datatype/uuid

	$ bash$$ uuid create
	2fc83419-df73-4cfd-bf9d-85634c8370fd

	$ bash$$ uuid validate 2fc83419-df73-4cfd-bf9d-85634c8370fd || echo INVALID
	$ bash$$ uuid validate 2fc83419-df73-4cfd-_f9d-85634c8370fd || echo INVALID
	INVALID

### Data types: handling intervals of timestamps

	$ export TZ=UTC
	$ date
	Sat Nov 28 14:05:21 UTC 2015

	$ source datatype/tsinterval

	$ delta=$(bash$$ tsinterval create yesterday)

	$ date -d @$(bash$$ tsinterval get_t0 $delta)
	Fri Nov 27 00:00:00 UTC 2015
	$ date -d @$(bash$$ tsinterval get_t1 $delta)
	Sat Nov 28 00:00:00 UTC 2015

### Data types: comparing version strings

	$ source bashlets datatype/version

	$ bash$$ version sort 1.44 1.4 1.4.4 1.4.4a 1.4-1234
	1.4
	1.4-1234
	1.4.4
	1.4.4a
	1.44

### Cache: passing data around

	$ source bashlets cache/fs

	$ cache=$(bash$$ fs create)

	$ # set key/value in a subshell...
	$ ( bash$$ fs set $cache question 'To be, or not to be...' )

	$ # read value in the parent shell
	$ bash$$ fs get $cache question
	To be, or not to be...

	$ bash$$ fs destroy $cache

### Character streams: converting formats without external tools

	$ source bashlets stream/convert

	$ cat << ??? | bash$$ convert unix2dos | file -
	> Shall I compare thee to a summer's day?
	> Thou art more lovely and more temperate.
	> Rough winds do shake the darling buds of May,
	> And summer's lease hath all too short a date...
	> ???
	/dev/stdin: ASCII text, with CRLF line terminators

### Math: manipulating complex numbers

	$ source bashlets math/icomplex

	$ i=$(bash$$ icomplex create 0 1)
	$ bash$$ icomplex to_real $(bash$$ icomplex square $i)
	-1

### User eXperience: enjoying a basic REPL cycle

	$ source bashlets ux/repl

	$ bash$$ repl start
	> quit
	$
