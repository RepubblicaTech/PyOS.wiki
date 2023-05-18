From PythonOS version Next and beyond, the system incorporates error codes in its boot process.

The developer (me) tried to make error codes as understandable as possible.

Let's try to understand them.

## 1. Structure

The structure of PyOS error codes are really simple:

`P` x `ABCDE` `1234`

`P` is the boot phase where the error occured.

It's either `P`: Preboot, `B`: Boot, `L`: Login, `S`: Shell
