You can install **statnetweb** on your local machine and have it run there.  This is the preferred option if you want to run the app offline, as it does not require access to the internet during run time.  

Local installation requires that you have already installed **R**, and from **R** you will need to install **statnetWeb** and the packages it depends on.  You can cut and paste the following code to install and launch the app:

```
install.packages("statnetWeb") # automatically installs the dependencies
library(statnetWeb)
run_sw()
```

When you launch the app, it will create a new window that it runs in.  You should expand that window to full-screen to ensure that you can see all of the tabs and options.

Because the application runs in separate window when you launch, closing the window ends the application (you will be returned to your R console).  There is no time limit (as there is in the online shinyapps.io version), but once you close the browser window you can not restart and return to where you left off.  If you want to preserve your output, you will need to save the plots and summaries before closing the window.