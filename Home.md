Welcome to the Muse-Analysis-Tools wiki!


# Muse-Analysis-Tools
 
### Algorithmic Biofeedback Control System - Chart Tools

This script wil generate a number of charts from Muse headband EEG CSV data files created by the Mind Monitor app.  Future versions of these tools will support Muse DIrect and Muse Lab files.

Install instructions:

1) Download the archive file, save in a temp directory
2) Unzip the file:  
`$ unzip Muse-Analysis-Tools-master.zip`
3) Change diretory into the Muse-Analysis-Tools-master directory:  
`$ cd Muse-Analysis-Tools-master`
4) Run the setup.py to install the application:  
`$ python3 setup.py install`  

This application requires **Python version 3** installed on your computer. To check for which version of python you have installed simply bring up a terminal/console and type in "python", the version number is in the prompt when starting. 

--------------------------------------------------------------------

Usage:
1) Change directory to where the Mind Monitor CSV files are located.  
2) Startup the application: analyze_mind_monitor_data.py
3) Select the options and CSV file you want to process.
4) Make plots!


--------------------------------------------------------------------

Notes:
1) Output images and session data are created within the same directory that the CSV files live.  This will change in the future to allow the user to select the output directory.



--------------------------------------------------------------------

Options: 


~~~

$ analyze_muse_data.py -h 
 
usage: analyze_muse_data.py [-h] [-c CSV_FILE] [-v VERBOSE] [-d] [-b] [-p]
                            [-e] [--plot_3D] [-i] [-s STEP_SIZE] [-ps] [-f]
                            [-lc LOWCUT] [-hc HIGHCUT] [-o FILTER_ORDER]
                            [-l LOGGING_LEVEL]

optional arguments:
  -h, --help            show this help message and exit
  -c CSV_FILE, --csv_file CSV_FILE
                        CSV file to read)
  -v VERBOSE, --verbose VERBOSE
                        Increase output verbosity
  -d, --display_plots   Display Plots
  -b, --batch           Batch Mode
  -p, --power           Plot Power Bands
  -e, --eeg             Plot EEG Data
  --plot_3D             3D Display Plots
  -i, --integrate       Integrate EEG Data
  -s STEP_SIZE, --step_size STEP_SIZE
                        Integration Step Size
  -ps, --power_spectrum
                        Analyze Spectrum
  -f, --filter_data     Filter EEG Data
  -lc LOWCUT, --lowcut LOWCUT
                        Filter Low Cuttoff Frequency
  -hc HIGHCUT, --highcut HIGHCUT
                        Filter High Cuttoff Frequency
  -o FILTER_ORDER, --filter_order FILTER_ORDER
                        Filter Order
  -l LOGGING_LEVEL, --logging_level LOGGING_LEVEL
                        Logging verbosity: 1 = info, 2 = warning, 2 = debug

  ~~~~







