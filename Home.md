Indelible Virtual SAN
=====================

Indelible Virtual SAN provides virtual disks backed by Indelible FS files.
The current implementation provides access via iSCSI.

Management of the volumes can be done via the [[Indelible Virtual SAN REST API]]

Virtual disks are cached locally to the Indelible Virtual SAN server.  A single server can
provide multiple virtual disks.  Blocks are tracked by their [[CASIdentifier]] 
and the server shares identical blocks between disks, using a copy-on-write strategy.
Disks are available as soon as they are created with blocks being
faulted on demand.  The complete virtual disk image is read in
the background.

Disks map one-to-one with IndelibleFS files.  Changes to
a disk are commited in write-back mode to the IndelibleFS file.
