# Stage 0

## Extended Read Sectors
When we want to load sectors to be able to execute/read the data stored in the image,
we need to specify how the number of sectors to read. First we need to specify the destination
by setting `dap_dest` (dword) after which we specify the sectors to read, and finally, the start
of the sectors to read by using logical block addressing.

The example can be seen down below.

### Example
```
	; BIOS give us the booting drive index in dl
	; dap_dest = buffer address (where the data will be copied to)
	; dap_sectors = how many sectors to read
	; dap_lba = the first sector you want to read and write
	mov	dword	[dap_dest], 0x7e00
	mov	word	[dap_sectors], 1
	mov	dword	[dap_lba], 0x1
	call	disk_load_lba
```

## What is logical block addressing?
<!-- TODO: make this more in-depth -->
Logical block addressing (LBA) is used to specify blocks of data in storage devices.
It uses a linear addressing scheme, meaning blocks can be found using a integer index.
Below, this is how LBA would be translated into Cylinder-head-sector (CHS) addresses.

![image](https://github.com/user-attachments/assets/b6c57de3-196f-4a79-bf6b-9e67d141787a)

### disk_load_lba function
NOTE: dl is commented out as its assumed it will never change (dl is initialised to 0 on boot).
```
; dl = drive index
; si = address of disk address packet
; automatically loads to drive 0
disk_load_lba:
	pusha

	mov	ah, 0x42
	; mov	dl, dl
	mov	si, dap
	int	0x13
	; carry bit set if err
	jc	.disk_lba_err

	popa
	ret
```