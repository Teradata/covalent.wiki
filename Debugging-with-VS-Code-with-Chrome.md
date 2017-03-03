# Setup VS Code to Attach to Chrome for Debugging

1) Launch VS Code

2) Click on Extensions Button

![extensions button](https://cloud.githubusercontent.com/assets/10502797/23568866/7868f660-0011-11e7-867e-c5ed4951e253.png)

3) When extension list appears in the search box search for ‘chrome’

![screen shot 2017-03-03 at 1 06 03 pm](https://cloud.githubusercontent.com/assets/10502797/23569024/304ab778-0012-11e7-987d-05515609149a.png)

4) Install the ‘Debugger for Chrome’ extension

![screen shot 2017-03-03 at 1 06 48 pm](https://cloud.githubusercontent.com/assets/10502797/23569064/517e64da-0012-11e7-99df-e643ba1aacc7.png)

5) After installing click to Relaunch VS Code

6) Once VS Code is up Go to View->Debug

![screen shot 2017-03-03 at 1 09 30 pm](https://cloud.githubusercontent.com/assets/10502797/23569137/b00df196-0012-11e7-8ae2-e59de45aa154.png)

7) Under the ‘No Configurations’ drop down 

![screen shot 2017-03-03 at 1 10 21 pm](https://cloud.githubusercontent.com/assets/10502797/23569159/c8b6c2e0-0012-11e7-9a3e-3a2e6db84a67.png)

8) Pick ‘Add Configuration’

![screen shot 2017-03-03 at 1 11 02 pm](https://cloud.githubusercontent.com/assets/10502797/23569174/e3fa5102-0012-11e7-8efa-c7653ac403a1.png)

9) When launch.json comes up in editor pane, pick Chrome: Launch

![screen shot 2017-03-03 at 1 11 45 pm](https://cloud.githubusercontent.com/assets/10502797/23569205/ffd9cf42-0012-11e7-8d4b-dca698790c3d.png)

10) Change the url port to 4200

![screen shot 2017-03-03 at 1 12 41 pm](https://cloud.githubusercontent.com/assets/10502797/23569246/1e211546-0013-11e7-874a-f4a20339fac3.png)

11) Save file

12) Under Configuration Drop down pick Launch Chrome

![screen shot 2017-03-03 at 1 13 22 pm](https://cloud.githubusercontent.com/assets/10502797/23569272/366bf0d0-0013-11e7-887f-a965b7bf567e.png)

13) Make sure all Chrome windows are closed if you want to attach without first launching chrome.  If you want to keep other chromes open and attach to a different one then manually start a chrome that can be attached to with this command:

`/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222`

14) Click Play button

![screen shot 2017-03-03 at 1 14 48 pm](https://cloud.githubusercontent.com/assets/10502797/23569313/70293b3e-0013-11e7-9ed0-6296079cbcb0.png)

15) Set a breakpoint in a ts file by clicking on left of line number

![screen shot 2017-03-03 at 1 15 42 pm](https://cloud.githubusercontent.com/assets/10502797/23569327/8a645600-0013-11e7-9d97-bd54f7a3e964.png)

16) Go to page where that line is executed in Chrome

17) See it hit the breakpoint and use controls to step through file

![screen shot 2017-03-03 at 1 16 40 pm](https://cloud.githubusercontent.com/assets/10502797/23569348/aede14ee-0013-11e7-8bb1-18c230fc6253.png)