The making of this page is still in progress, So it's not complete... yet.


# The TSI-File Format Within Traktor Mapper

Inside my TraktorMapper, the entire TSI is loaded in custom made classes.
I'll sum them up for you here.


## Entire TSI-File

The TSI-file consists of multiple independent 'mappings', therefore all the different mappings end up in a
    List<TSIFile> files = new List<TSIFile>();


## TSIFile

### private string Type

Type of mapping used. (MIDI/Keyboard/...)

### private int DeviceTarget

Wich deck to target

### private string ConfigVersion

Shows the version

### private string FileComment

Comment that's with the file