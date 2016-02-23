The tapio program
=================

Copies data from tun/tap interface to the standard input/output, a basic building block for creating VPNs (virtual private networks).

Interface
---------

<blockquote>
<tt>tapio <i>device</i></tt>
</blockquote>

This program opens a previously created tun/tap device, sets its mode to 000 to indicate it is in use, and loops foverver copying the standard input to the tap device and whatever comes from the device to the standard output.

On exit, it reverts the device's mode back to what it was before.

If the device it not specified, it tries <tt>tap0</tt>, <tt>tap1</tt>,... up to <tt>tap999</tt>.

Limitations
-----------

Packets coming from or to the tap device or the standard input/output must be at most 4,096 bytes in length. Any more than that will be truncated.

See also
--------

   * A minimal VPN with tapio and ucspi-*
   * A compressing VPN with tapio, compressbox and ucspi-*
   * A secure VPN with tapio, secretbox and ucspi-*
