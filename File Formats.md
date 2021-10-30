# File Formats
Mole, aswell as other SMW romhacking tools use a bunch of often undocumented file formats,
this page will serve to describe in detail all the file formats Mole uses internally,
aswell as all the formats it supports to import or export

## Table of contents
1. Import-/Export-able formats
	1. ROMs (`*.sfc, *.smc`)
	2. Graphics (`*.bin`)
	3. Palettes (`*.pal`)
	4. Map16 (`*.map16`)
	5. Levels (`*.mwl`)
	6. Patches (`*.asm`)
2. [Internal project formats](#internal-project-formats)
	1. [Compressed projects (`*.moleproj`)](#compressed-projects)
	2. [Hashes (`*.sha1`)](#hashes)
	3. Stacks (`*.stk`)
	4. Cached pointers (`*_ptr.bin`)
	5. [Cached data (`*_dat.bin`)](#cached-data)
		1. [Global header](#cached-global-header)
		2. [Graphics](#cached-graphics)
	6. Backups
___
## Import-/Export-able formats
WIP

## Internal project formats
<a id="internal-project-formats"></a>

### Compressed Projects (`*.moleproj`)
<a id="compressed-projects"></a>
- ### Size:
	Variable
- ### Contents:
	Tarred and compressed Mole project folder
- ### Description:
	These files are shareable versions of the similarly named `*_moleproj` folders generated when a ROM is imported into Mole,
	All the files in the project folder (with a couple exceptions listed bellow) will simply be tarred together into a single file, and compressed with gzip.
	The custom file extension is purely cosmetic.

	(For more information on the tar format see [this](https://www.gnu.org/software/tar/manual/), and similarly for more info on the gzip format see [this](https://datatracker.ietf.org/doc/html/rfc1952))

	To allow for legal sharing of `*.moleproj` files:

	When exporting Mole will seemlessly exclude the clean ROM file usually present, and replace the users modified ROM with a `*.bps` patch instead.

	When importing Mole will ask the user for a clean ROM and seemlessly create the modified copy using the patch.

___
## Hashes (`*.sha1`)
<a id="hashes"></a>
- ### Size:
	40 bytes
- ### Contents:
	SHA1 Digest
- ### Description:
	These files are simply binary representations of SHA1 digests of various other files, these files are used to verify the integrity of the files within a mole project to assure they are still up to date and haven't been tampered with, if for example the ROM is edited externally, any cached data or pointers files need to be regenerated, an extra backup entry will be written for these external changes, etc...

___
## Stacks
WIP

___
## Cached pointers
WIP

___
## Cached data
<a id="cached-data"></a>
- ### Size:
	Variable
- ### Contents:
	Variable, data generate by computationally expensive operations that shouldn't need to be repeated if possible
- ### Description:
	These files hold various kinds of cached data for computationally expensive operations such as graphics decompression, due to the large variety of data these files can contain the file always begins with a global header which contains information on what kind of data follows, immediately followed by the cached data itself, some of these variations need further specification due to their complexity.
- ### Specs:
	| Offset |      Name     |      Size      |                             Description                            | Optional? | Repeateable? |
	|--------|:-------------:|:--------------:|:------------------------------------------------------------------:|-----------|--------------|
	| 0x00   | Global Header | 16 bytes       | Holds information used to assist Mole in importing the cached data | No        | No           |
	| 0x10   |      Data     |    Variable    |               Holds the actual data Mole will import               | No        | No           |
	- ### Global Header:
		<a id="cached-global-header"></a>
		| Offset |  Name |   Size   |                                Description                               | Optional?   | Repeateable? |
		|--------|:-----:|:--------:|:------------------------------------------------------------------------:|-------------|--------------|
		| 0x00   |  Type |  2 bytes |               Helps Mole identify what kind of file this is              | No          | No           |
		| 0x02   |  Info | 14 bytes | Other important information about the file that may or may not be needed | Yes, fill 0 | No           |
	- ### Type 0x00, Graphics:
		<a id="cached-graphics"></a>
		| Offset |  Name  |                  Size                  |                                                    Description                                                   | Optional? | Repeateable?             |
		|--------|:------:|:--------------------------------------:|:----------------------------------------------------------------------------------------------------------------:|-----------|--------------------------|
		| 0x10   | Format |                 1 byte                 | Which of the 5 graphics formats available the following Data chunk is encoded in.<br>Expandable up to 16 formats | No        | Yes, after a Data chunk  |
		| 0x11   |  Size  |                 2 bytes                |                                         Size of the following Data chunk                                         | No        | Yes, after a Format byte |
		| 0x13   |  Data  | Variable, based on previous Size bytes |                                            Decompressed graphics data                                            | No        | Yes, after Size bytes    |

___
## Backups
WIP
