# Getting the code
* Clone the code with the command:
```
git clone https://github.com/cms-gem-daq-project/xhal.git
```
* Navigate to release area in your browser: [XHAL release area](https://github.com/cms-gem-daq-project/xhal/releases)
* Checkout the tag corresponding to desired release:
```
git checkout tags/<tag_name>
```
* Run the special script to retrieve binaries:
```
python .github/get_binaries -t <tag_name> -l .github/uploads.cfg
```