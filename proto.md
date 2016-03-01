    struct { //not system
        not_system:1, //1
        not_urgent:1,
        Event / Not Cmd:1
        Group / Not Device:1
        Not Fragmented:1
        Dst address:8
        Src address:8
        union {
            Seq number:8 when fragmented,
            1st byte of payload 
        }
    }

    struct { //system
        not_system:1, //0
        not_urgent:1,
        Event / Not Cmd:1  //hearbeat
        Group / Not Device:1
        Not Fragmented:1
        Dst address:8
        Src address:8
        union {
            Seq number:8 when fragmented,
            1st byte of payload 
        }
    }
