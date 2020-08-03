You can also install **statnetweb** on your local machine.  This requires that you have already installed **R**, and from **R** you will need to install **statnetWeb** and the packages it depends on.  You can cut and paste the following code to install and launch the app:

```
install.packages("statnetWeb") # automatically installs the dependencies
library(statnetWeb)
run_sw()
```

When you launch the app, it will throw up a window to run in.  You should expand that window to full-screen to ensure that you can see all of the tabs and options.  You also have the option of viewing it in the tab of a standard browser.

Here, too, because the application runs in separate window when you launch, closing the window ends the application (you will be returned to your R console).  There is no time limit, but once you close the browser window you can not restart and return to where you left off.  If you want to preserve your output, you will need to save the plots and summaries before closing the window.