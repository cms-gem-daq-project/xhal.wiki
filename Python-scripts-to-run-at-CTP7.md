# Intro
* All the files required to run the python scripts at CTP7 are located under python/ctp7/
* The python/reg_interface/ scripts are now also CTP7-compatible
* They has to be placed at CTP7 with anticipated location: ~/apps/calibration_scripts
* NB: please clean up any taken data at CTP7 after you done

***

# Reg Interface utility (reg_interface.py)
usage:
`reg`

This script provides a CLI for read/write registers and few useful expert tools. It uses xml address table or a pickle snapshot of parsed xml. There's no lxml python module at the CTP7, so the pickle file has to be created at the host and copied to the CTP7. Pickle files are perfectly cross-platform. In order to generate new pickle file simply remove the old one created by the scripts under `$XHAL_ROOT/etc/` and run the `$XHAL_ROOT/python/reg_interface/reg_interface.py` again.

The current version of scripts uses GEM_PATH env variable instead of hardcoded path to the library and xml/pickle files as it was before. It is pointing to the write-protected area by default. So if you need to play with different versions of lib and/or xml/pickle files you need to make a test area and point the GEM_PATH there.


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