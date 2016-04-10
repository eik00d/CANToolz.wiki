## mod_stat

This module is designed for CAN traffic sniffing and analyses. Module receives CAN frame from PIPE and saves it in the memory

### init parameters

**uds_shift**  - optional. default value is  8. 

This parameter tells module which offset should be used for UDS response ID. By default response ID on UDS request is +8 to ID of UDS request.

**meta_file** - optional. no values by default.

Path to a meta file that will be used for this traffic. Meta file describes already known things in the traffic. Metafile format (and possible features):

    1800:id_descr:Description text
    1900:id_index:0-2-1

first row is ID, second type of meta-data and third is data. Currently module support two types of metadata:

_id_descr_ - Comments. The text field that will be added to user-output for all packets with chosen ID. This will help to identify already known CAN frames and sort and keep knowledge.

_id_index_ - Custom defragmentation rule. If you know, that all frames with that ID  fragmented, and some bytes are index/counter byte, then you can tell mod_stat to rebuilt all chain. In this example (0-2-1) we are telling mod_stat that index bytes are from 0 to 2nd position and counter starts at value 1:

`00 01 61 61`
`00 02 62 62 `

 