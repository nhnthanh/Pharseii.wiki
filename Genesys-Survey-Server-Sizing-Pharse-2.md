6.2.2.1	Genesys Survey Server Sizing
No additional hardware required, GSS should be deployed on host CC-ADMRPTUI-102.deltavn.vn
However, 50GB extra disk space should be allocated to Application (d) drive.

Survey comments are stored in the file system where the application resides, in .WAV files. The audio format depends on the region and GVP equipment used. Another is for local log file generation.  Each application may be configured to generate detailed, application-specific activity records to local ASCII text files.  This detailed logging level is neither necessary nor advisable once applications are deployed into production but provides a useful debugging tool during unit testing and enterprise integration phases.  There should be enough disk space allocated to capture 7 days of detailed logs for each application on that platform.  Allocating 50 GB per platform for local log files should be sufficient.

