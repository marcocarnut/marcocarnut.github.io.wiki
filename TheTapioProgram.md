The tapio program
=================

Synopsis
--------

<blockquote><pre>
tapio <i>device</i>
<pre></blockquote>

This program opens a previously created tun/tap device, sets its mode to 000 to indicate it is in use, and loops foverver copying the standard input to the tap device and whatever comes from the device to the standard output.

On exit, it reverts the device's mode back to what it was before.

If the device it not specified, it tries <tt>tap0</tt>, <tt>tap1</tt>,... up to <tt>tap999</tt>.

