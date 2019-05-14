Each weather station needs to be visited approximately every 30 days to download the data and relaunch the sensors. Follow these steps. 
  - Reset the logger, at the beginning of each experiment, once all sites have been planted and all SMP are in the ground. 

1. Clear debris from around weather station and sensors.
2. Check sensors for position and cleanliness.
3. Open logger box and check that the green `logging` light is still blinking. If it is not blinking, the data storage space may be filled or the battery may have died.
4. Open HoboWare software on laptop. If not already done, set the following preferences. File > Preferences > Column header > uncheck 'Include logger serial number' and > uncheck 'Include sensor serial number or label if available.' 
5. Connect laptop to logger with USB chord.
6. From HoboWare Menu: Choose `Device` > `Readout` > `STOP`
7. Wait for data to download to computer.
8. `Save` data in the format `YYYYMMDD-twodigitblocknumber.dtl` (e.g., `20181129-01.dtl`). The date should correspond to the current date that you are downloading the data and the block to your current location [01, 04, 14, 15]
9. Provide `Description` in same format as data file and click `PLOT`.
10. Choose the `Export Data Table` icon from the top menu bar and click `EXPORT`. Be sure that it is a `.csv` with a name that shares the format of the previous data file and click `SAVE`.
11. Relaunch the weather station: `Device` > `Launch`
      - Name the run as per the standard format.
      - Check that there are seven (`7`) devices recognized by the logger.
      - Check battery level.
      - Logging interval: `1 min`
      - Stop logging: `When memory fills`
      - Click `START`.
      - If you get a pre-launch warning about the battery: `Launch anyway`
12. Check that that green logging light is blinking.
13. Remove USB connection.
14. Check desiccant and replace if necessary.
15. Close box.