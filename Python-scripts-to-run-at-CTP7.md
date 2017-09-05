# Intro
* All the files required to run the python scripts at CTP7 are located under python/ctp7/
* They has to be placed at CTP7 with anticipated location: ~/apps/calibration_scripts
* NB: please clean up any taken data at CTP7 after you done

***

# DAC calibration routine (dacScan.py)
usage:
`python dacScan.py <params>`

parameters:
* -g: int, GTX link number, default 0
* -n: number of events per scan point, default 10, should not increase 100
* --filename: output filename, default DACData.dat

List of scans to perform is stored in the source code, ll38-50. Do not modify unless you know very well what are you doing.

This script will produce the output file with data in text format. After the scan is done, copy the output file to the host PC with secure copy command:

`scp texas@eagleXX:~/path_to_file/your_scan_results.dat /path_to_file_at_host_PC/`

Now you can convert the results to a ROOT tree using the makeDACtree.py script from python/extras/
it has following parameters:
* -g: int, GTX link number, default 0
* -i: input filename, default DACData.dat
* -f: output filename, default DACData.root