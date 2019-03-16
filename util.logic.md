# The package ai.play.devtech.util.logic has a few, miscellaneous and questionable utilities.
   ## DoNothing
       1. Ever wish the compiler would just shut the fek up?
       2. Yes I know this isn't right, but let me just test this, please, leave me alone.
       Example: `while(true) dosmth;` can now be replaced with `while(DoNothing.retTrue()) dosmth;` so now u can test your loops without the compiler screaming in your face.
   ## ExceptionWrapper
      1. reee, I don't want to catch this IOException, if it fails it fails, this class simply wraps any exception some code might through into a runtime exception, meaning you don't need to put one of those ugly try-catches all over your code.
      Example: `new ExecutionWrapper<Void>(() -> method()).run()` or `int i = new ExecutionWrapper<Integer>(() -> method()).run()`
   ## If
      it only has 1 method right now, and it's purely for the 1 liners, If.ifT(predicate, runsiftrue, runsiffalse)
   ## Lock
      this is for better thread safeing of code, this is used in the simpleapicache, it allows to to use custom locks, based on an id, so for example, let's say you wanted to make a web scraper, you don't want to request the same website twice, so if you lock the requested url and insert the content into a cache unlock it after, you can make sure u don't call the same website twice.
   ## Try
      these are a try catches but in lambda form /shrug
