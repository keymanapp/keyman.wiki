This is just some brief in structions I was given when interacting with the mozilla team. Far more indepth info can be found in their documentation but I thougt I would record the insturctions I recieved as the where helpful.

Firefox logging and bicection
Ross: Could you bisect the regression point with [mozregression](https://mozilla.github.io/mozregression/install.html)? That won't use your profile directly unless you choose such option in the UI so that you can do it without dataloss.


# Firefox to log keyboard event handling
1. Open a testcase in a tab
1. Open about:logging in another tab
1. Choose "Logging to a file" radio button and type a path to save the log into the text field, then, press "Set Log File" button
1. Set "New log modules:" field to KeyboardHandler:4,IMEHandler:4,sync and click "Set Log Module" button.
1. If you see "Start logging" button in top of the page, click it.
1. Back to the tab loaded the testcase with mouse
1. Click the editor and do the minimum steps to reproduce the bug
1. Back to the tab loaded about:logging with mouse
1. Click the "Stop logging" button
1. The Log file is available the path set above.


# Bisect Firefox Builds 
You bisect a regression point with [mozregression](https://mozilla.github.io/mozregression/install.html)? It doesn't user your profile directly unless you choose such option in the UI so that you can do it without dataloss.