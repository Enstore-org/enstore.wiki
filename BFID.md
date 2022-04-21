### Bit File ID (BFID)

The BFID is the identifier used to uniquely specify files in the Enstore database. Note, however, that Enstore also uses (filesize, crc) to determine file uniqueness. So, Enstore may consider two files with distinct BFIDs to be the same if their filesize and crc match.

The BFID has the following structure:

[<prefix{4}>|<timestamp{10}>|<counter{5}>]

For example, CDMS146237731400003:
* prefix=CDMS
* timestamp=1462377314 (Wed May  4 10:55:14 2016, that’s the creation time)
* counter=00003 (This was the 4th file written during the second specified by timestamp)

BFIDs are also stored in PNFS layer 1 by the encp client.