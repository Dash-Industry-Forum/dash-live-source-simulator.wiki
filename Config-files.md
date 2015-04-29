## Content Config Files

There is one config file for each VoD content resource. It can be used with multiple manifests, and should include all the representations that should be accessible (as a comma-separated list).

All representations for the same ContentType must have the same track_timescale in the init segments. This timescale should be in the config file, and is extracted automatically by the dashanalyzer.py tool.

The config-file `testpic_2s.cfg` for the testcontent testpic_2s looks like:


    [General]
    version = 1.0

    [Setup]
    default_tsbd_secs = 300
    segment_duration_s = 2
    first_segment_in_loop = 1
    nr_segments_in_loop = 1800

    [audio]
    representations = A48
    timescale = 48000

    [video]
    representations = V300
    timescale = 90000
