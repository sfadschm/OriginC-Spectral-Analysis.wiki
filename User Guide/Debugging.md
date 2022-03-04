# Debugging

If you need to debug the runtime of any function from this library or
your own, you can use the new *timer(*string *label)* method.

1.  Skipping the *label* parameter resets the timer without output:

    *timer()*; (no output)

2.  To generate output, pass a descriptor to the *label* parameter:

    *timer(*"Transpose Sheet"*)*; (Transpose Sheet: 19 ms)
