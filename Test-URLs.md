Here are some example URLs to the dev-version of the live simulator running on the the DASH-IF server.
To get the corresponding URLs to the master version, replace livesim-dev with livesim.

*Basic 24/7* 

    http://vm2.dashif.org/livesim-dev/testpic_2s/Manifest.mpd

*24/7 with changed minimumUpdatePeriod and timeShiftBufferDepth*

    http://vm2.dashif.org/livesim-dev/mup_300/tsbd_500/testpic_2s/Manifest.mpd 

*10-min cycle with 8min session and 5 different MPDs in this interval*

    http://vm2.dashif.org/livesim-dev/modulo_10/testpic_2s/Manifest.mpd 

*A new period every 3 min (20 times/hour)*

    http://vm2.dashif.org/livesim-dev/periods_20/testpic_2s/Manifest.mpd

*SCTE35 Ad Splice cues 2 times per minute*

    http://vm2.dashif.org/livesim-dev/scte35_2/testpic_2s/Manifest.mpd 

*UTCTiming in the manifest*

    http://vm2.dashif.org/livesim-dev/utc_direct-head/testpic_2s/Manifest.mpd 
