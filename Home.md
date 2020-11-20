Welcome to the ifitsync wiki!
A few issues that are coming up while writing this script:

* The summarized values are due to Google Fit API not accepting some of the values provided by iFit because they are "Out of Range".

* I have limited the iFit API requests to just the last 5 items to improve performance. If you need to bulk upload the history to date, simply change the IFIT_HIST_URL as per the comment in get_ifitaccount.py (line 81)
* I have changed the workout type from "Running (treadmill)" integer 58 to "Running" integer 8. This is due to the fact that Google Fit will not show the route when it is set to Treadmill. You can change if you don't care about the map it is under the UploadIfitSessionToGoogle function.
* If you have Google Fit on your phone or other device, please note that the activity recorded on them is prioritized and the info you upload will not show. Also, it prefers the GPS location received from your phone which may show weird routes if it acquires your location when you are on the treadmill. If you care about the route maps, you should turn off GPS while on the treadmill or set the app to only track location when open.


