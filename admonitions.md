This wiki page contains a list of the current admonition-like elements in the original ldmud documentation. It just exists for the purpose of discussing what admonition names to use in the final documentation source. I've sorted this by the number of occurrences, because "note" is much longer than any other section, and I didn't want to fatigue you before you get there :)

### caveat

- Arrays are considered exploded strings, ie. arrays of char codes, and are 'imploded' up to the first non-number entry, whatever

### misc

- Internally structs can be identified by the ID string returned from get_type_info(). This string contains the name of the struct, the name of the program its type was defined in,

### tips

- If you want to make sure that no element is more than once in an array you can use the following: a = m_indices(mkmapping(a));

### limits

- There are some size limitations in PCRE but it is hoped that they will never in practice be relevant. The maximum length of a compiled pattern is 65539 (sic) bytes. All values in repeating quantifiers must be less than 65536. There
- 64 bit wide integers can only be parsed losslessly on hosts with a 64 bit wide LPC int and json-c library newer than 0.90.
- Only mappings with a width of 1 value per key and only string keys can be serialized.
- 64 bit wide integers can only be serialized losslessly on hosts with...

### remarks

- Unused memory in the allocated mapping will be freed during the so-called compacting of the mapping. This is done during the data-cleanup or the garbage collection. The time between
- Note that in contrast to present(), this efun never searches in the environment of <env>.
- The resulting string is at most 511 character long.
- An incomplete list of telnet negotiations this hook is called for includes the following:
- If in a low_memory condition when the memory reserves have been used already and they could not be re-allocated after a garbage collection slow_shut_down() is called instead of calling this function again.

### warning

- If done unintentionally and within a loop, you can quickly cause the game to run out of memory!
- The additional syntax forms using "in" as keyword are meant to make re-engineering of MudOS objects easier. Do not use them for newly written code, as they may not be available in future.
- Do not call __INIT() yourself, overload, or use it directly in any other way. The implementation of the variable initialization may change at any time.
- Using this function is EXTREMELY dangerous. A single bug, and you are forever (i.e. until the next reboot occurs) caught in the room.
- these files can be very large, and if the driver is low on memory there is a certain crash probability.
- Careless use of this efun can cause great confusion for both driver and clients! The efun exists mainly to support PSYCmuve, and may vanish if a more consistent way of handling network connections is introduced.
- If the object ob is moved inside <some actions>, then next_inventory() will return an object from the new inventory of ob. You also shouldn't call next_inventory() on destructed objects. So in case of move and/or destruction the following

### bug/bugs

- Not all aspects of the options are mentioned to keep this doc at a reasonable size. Refer to the RFCs to get more confused.
- This manpage might be not quite up to date with the implementation.
- This function seems to be due to frequent changes as the driver develops resp. is debugged.
- In charmode, it is not possible to receive the NUL character and pass it to the mudlib: internally the NUL character has magical properties.
- __FLOAT_MIN__ is not serialized/parsed losslessly.
- A non-blocking connect() doesn't imply a non-blocking forward name resolution. If you provide a hostname instead of an IP address to connect to, the driver will block until
- Values of i < 0 are treated as if i == 0 was passed - this is historic.
- Using process_string() can lead to severe security problems.
- If the replacement program contains virtually inherited variables, it must be the first inherited program. Without this restriction, the wrong variables would survive the replacement process.
- Reference ranges like reverse(&(a[1..2])) are not supported.
- If the <host> is given as a fully qualified name (instead of an IP address), the execution will block until the name is resolved.
- It is currently not possible to directly restore the original current object. So instead of writing
- There is no conversion specification for the phase of the moon.
- The cast notation only works if the precise type of <value> is known at compile-time. This will not be fixed - use the function form instead.
- This handling of light by the parser is inappropriate for most purposes: If you put a burning candle into a safe, the safe will start to emit light.

### formal note/notes (currently in a NOTE/NOTES section, or prepended with `NOTE:` or `Note:`

- Nowadays it is most of the time preferable to use an array constructor, a list surrounded by '({' and '})', e.g. ({ 1, "xx", 2 }) will construct a new array with size 3,
- There is no #'for in LPC, you should use #'while for this.
- This driver bug is fixed somewhere below 3.2.1@131.
- This is the official man page concerning closures. If you find it hard to read maybe the Closure Guide is an easier introduction for you: See closure_guide(LPC) and closures-example(LPC).
- These manpages seem a bit antique, though still correct. For a better detailed help, invoke ed and use the ``h'' command. Also you could look into the man page for ed(1) on you nearest
- This only half the truth, there is lots more magic in the regexps.
- See the entry H_DEFAULT_METHOD in hooks(C) for a modification of this behaviour.
- The macro __LPC_INLINE_CLOSURES__ is defined when the inline closures as described here are available. If not defined, the driver implements a more restricted version
- "aab" & "a" -> "aa" but  ({ 'a','a','b' }) & ({ 'a' }) -> ({ 'a' }) Eventually the array behaviour will be changed to match the string behaviour.
- The closure operators are not described here.
- #include'ing structs does not what you think it does: in LPC it constructs a new struct type whereever it is included.
- In C, the grammar for switch() is...
- Your actual mudlib may name this lfun differently, "remove()" is just the traditional name.
- The \< and \> metacharacters from Henry Spencers package are not available in PCRE, but can be emulate with \b, as required, also in conjunction with \W or \w.
- The above is only particularly correct nowadays. Recently a package name "inetd" was published, that is based on the IMP mechanism in the driver (send_imp() and receive_imp()), but
- The option is more interesting than it looks here. For example it supports a mixed mode between linemode and charactermode, flushing the input at certain characters (at ESC or TAB for shell-like commandline completition). We suggest
- calls to 'alien lfun closures' (see symbol_function(E)) generate two entries on the stack if the bound object differs from the closure object: the first is for the bound object, the second for the closure object.
- this efun is computationally expensive.
- Make sure that this option can't be abused!
- filter() used with arrays behaves like filter_array(), but used with mappings is a generalisation of filter_indices().
- You should use GETDIR_NAMES|GETDIR_UNSORTED to get the entries in the same order as with GETDIR_SIZES and GETDIR_DATES.
- The path argument to this efun is processed by valid_read() in the mudlib master before being used. The mudlib may normalize this path (e.g. strip leading or trailing "/") and this may lead to expected
- the efun m_add() can be used to add all values for an entry at once.
- map() used with arrays behaves like map_array(), but used with mappings generalises map_indices()!
- Patterns of type: "%s %w %i" might not work as one would expect. %w will always succeed so the arg corresponding to %s will always be empty.
- On some machines a failed send_udp() will not be registered until the next send_udp() - the latter one might return '0' even if itself was successful.
- An X509 certificate can have more than one object with the same name.
- since version 3.2@232, write_bytes() is able to append to the file.
- The main use of alists, storing data associatively, is now better performed by mappings. Alists are needed for more extreme situations only.
- Patterns of type: "%s %w %i" might not work as one would expect. %w will always succeed so the arg corresponding to %s will always be empty.
- On some machines a failed send_imp() will not be registered until the next send_imp() - the latter one might return '0' even if itself was successful.

### informal note/notes (phrasing suggests they could be turned into formal notes)

- (Note that the syntax with the arrow "->" for call_other()s cannot be used, #'-> does not exist. You have to use #'call_other for this and give the name of the lfun to be called as a string.)
- Note also the missing #'return: it is not needed. The result of a lambda-closure is the last value computed.
- Note that an add_action() is treated like a call from within the object except the player who got the add_action() was forced (thus it is a simple way to secure an add_action() against forces, although this
- Note that this default visibility does not affect inherits.
- Note that using '#include "monster_coordinate.c"' instead of inherit won't work. While the objects would compile, the first call to track() would cause a runtime error of the type 
- Note that no set_weight() is required by the parser.
- Note that error messages will be given to the current user which will be the object itself or nobody.
- Note that the fields "NAME" and "UDP_PORT" should be present in every message. Very common are the fields "ID" (used whenever an reply is expected) and "SND" (the sender: he should receive the reply). These fields will not be mentioned in the list below.
- Note, however, that PCRE's interpretation of \G, as the start of the current match, is subtly different from Perl's, which defines it as the end of the previous match. In Perl, these can be different when the previously matched string was empty. Because PCRE does just one match
- Note that the sequences \A, \Z, and \z can be used to match the start and end of the subject in both modes, and if all branches of a pattern start with \A it is always anchored, whether PCRE_MULTILINE is set or not.
- Note that a circumflex is just a convenient notation for specifying the characters which are in the class by enumerating those that are not. It is not an assertion: it still consumes a character from the subject string, and fails if the current pointer is at the end of the string.
- Note that this function is hardly needed anymore, because arrays can be added by the + operator, and can be constructed and initialized by the ({ }) operator. The functions only use is to construct big empty arrays.
- Note the exchange of the coordinates x and y in the parameter list reflecting the sequenz in the gradient to angle transformation atan(y / x).
- Note that octal values of 100 or greater must not be introduced by a leading zero, because no more than three octal digits are ever read.
- Note that the old string str is not modified.
- Note that the pathname must be complete, which means there are no relative paths allowed.
- Note that any of the entries may be returned as 0.
- Please note that the counter may overflow, especially on 32 bit systems. As a result, it can also be negative.
- Note that this function does not use the H_MODIFY_COMMAND and H_NOTIFY_FAIL hooks; the notify_fail() efun is can be used, but must be evaluated by the caller.
- Note that fun is not called immediately but after pressing the RETURN key.
- Note that the players frontend is free to stay in linemode all the time: even if you request a single character, the player might be forced to type (and send) that character plus the return key. Usually your function
- Note that the list of input_to-s is treated as a flat list:
- Note that the total number of bits (ie the string length) stays the same.
- Note that exact order of the values in the resulting arrays is not specified, and may vary after any change to the mapping. The only guarantee given is that if m_indices() and m_values() are taken at the same time, the order of both results is identical.
- Note however that the resulting mapping always has one value per key.
- Note that if mapping m has more than one value per key, these are ignored: the resulting mapping always has one value per key.
- Also note that the behaviour of this function is different from map(<array>).
- Note that finding cleared bits after the last set bit is limited to the actual length of <str>.
- Note that the OIM_SIZE_xxx entries only give the size spent on the structures and pointers, not the size of the variable data, function code, and strings themselves.
- Note that arg has to be passed by reference to the efun, a.g. referencep(&x).
- Note that heart_beat()s are called only if there are interactive players in the game.
- Note that the actual time the reset occurs depends on when the object will be used after the given time delay.
- Note that the first call in b::fun2() finds c::fun3() because, for calls originating from b to a, the driver assumes that all shadows beyond c have already had their chance. The second call, however, was to b itself, which the gamedriver recognized as being
- Note that this is different from the way MudOS treats the input string. MudOS uses this syntax:
- Note that when using GnuTLS a call to tls_refresh_certs() while a connection is in the middle of a TLS handshake might cause an incorrect key to be used.
- Note that the string "12" will be converted to the array ({ 33, 34 }), and not ({ 33, 34, 0 }) (the LDMud versions prior to 3.3 returned the latter array).
- Note that an object is only reset by call to this hook if it has been used since the last reset.
- Note that the connection is at this time bound to the master object, and will be re-bound to the returned object.
- Note that the object(s) must be loaded by this function!
- Note that prg denotes the program actually executed (which might be an inherited one) whereas curobj is just the offending object.
- Note that the master is loaded first of all objects. Thus you shouldn't inherit an other object, nor is the compiler able to search include files (read: they must be specified with full path).
- Note that any of the the objects or programs might be destructed, ie. might be passed as 0.
- Note that the program name is not the file_name() of the object, and has no leading slash.
- Note that the the dimensions of the arrays are used the other way than in lisp to allow for faster searching.
- Note that if mapping m has more than one value per key, these are ignored: the resulting mapping always has one value per key.
- Also note that the behaviour of this function is different from map_array().
- Note that the dimensions of the arrays are used the other way than in lisp to allow for faster searching.
- Note that the auto-include-string is cleared when the master object is reloaded.
- Note that the value of the argument is added to the light of the current object.

### Summary

I did a quick run through our admoniition-like constructs above to read and attempt a categorization of them, and compile a list of what circumstances describe most. In short, our admonitions generally exist to inform the reader something about:

* documentation
    * may trip you up (is incomplete, dated, difficult, superficial, or incorrect)
    * some other document has additional relevant information
* code/feature
    * what risks does it pose?
        * security
        * bugs, code quality or maintenance cost
            * unreliable (implementation may change) due to known bugs, provisional status, deprecation/removal
            * behavior changed at some historical version (older un-updated code may now have subtle bugs; developers need to know this changed, etc.)
            * works in some (usually benign) way you might not expect (may be counterintuitive/unobvious, or just differ from how other similar/popular systems/languages handle it)
            - can be used for some task, but there's a better (often newer) way you should consider
            - affected by implementation or hard limits of driver, underlying system, or dependencies
            - has non-obvious usage requirements or prerequisites
        * performance/stability impact (crashes, memory use, long execution, blocking requests)
        * user experience (may strand, disconnect, unexpectedly message, mess up terminal)
    * how does it fit into developer's big picture?
        * you can accomplish some common task by doing X
        * you may be reasonably trying to accomplish X by doing Y, but for <some> reason you should do Z instead
        * you might expect X to work in some way, but it won't for <some> reason
        * you can do some neat non-obvious thing

### How others handle this

- Python and numpy just use note (An especially important bit of information about an API that a user should be aware of when using whatever bit of API the note pertains to.) and warning (In the interest of not scaring users away from pages filled with warnings, this directive should only be chosen over note for information regarding the possibility of crashes, data loss, or security implications.)
- openstack uses note (for a message of generic meaning.), warning (includes details that can be easily missed, but should not be ignored by a user and are valuable before proceeding.), caution (delivers information that prevents a user from mistakes and undesirable consequences when following the procedures.) and tip (wraps extra but helpful information.)
- accesstomemory uses note (We often use them to point out things like, "you must be logged in and have sufficient edit permissions to perform this action. See: User roles."), tip (We use Tips to offer alternative workflows, handy links and reminders, or useful insights into the current instructions.), important (Use an Important admonition to make sure a user is aware of a key step, or understands the consequences of an action.) and warning (Warnings are used when an action will have irreversible consequences, such as deleting a record - or occasionally to mention a known bug, if we think it might be a while before we are able to resolve the issue.)
- ceph uses tip, note, important (http://docs.ceph.com/docs/v0.79/start/documenting-ceph/)