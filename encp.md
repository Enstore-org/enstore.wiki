## Definition

encp is the client binary for transferring files to/from Enstore. Designed to have a simple cp-style syntax, it includes features like dynamic buffer size, automated crc checking, and configurable retries. It is written and maintained by Enstore developers and homed in this repository.

## Usage

encp is used by [[dCache]] to perform file transfers to and from Enstore. It is also used by the Enstore dev team for testing and direct file I/O during admin operations.

Although encp can in theory be run by end users directly, this is restricted in favor of managing files via [[dCache]].