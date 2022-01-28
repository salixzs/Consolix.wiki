Progress bar is there to indicate a long process progress, where you know how many steps process takes (either code blocks or record/object counts to process) before initiate a progress bar drawing.
Progress bar is drawn in separate thread - not blocking your main thread work. It has capabilities to show elapsed time together with completeness %.

# API

You initiate drawing and updating a progress bar with its object initialization and 

```c#
// 69 total process steps process 
using var progressBar = new ProgressBar(69, color: ConsoleColor.Green);
progressBar.Start();
for (int stepCounter = 0; stepCounter < 69; stepCounter++)
{
    progressBar.CurrentStep = stepCounter;
    // Code doing actual step job/processing
}
progressBar.Stop();
```

After `Stop()` method you can read `ElapsedTime` property of spinner if needed for some global elapsed time calculations.

![Progress bar](progress_bar.gif)