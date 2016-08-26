Welcome to the stock_composition_optimization wiki!

This software requires nlopt (http://ab-initio.mit.edu/wiki/index.php/NLopt,we find that nlopt' auglag minimize has memory leak when ret=NLOPT_FTOL_REACHED ,so you need to modify the source code auglag.c) which provides optimization(nlopt must be compiled with fPIC).
nlopt install steps:1. ./configure;2. sudo make && make install. And we use gsl-1.5.

This software is used to adjust the user's holding percentage of stocks for achieving the most profit in the future.install procedure is simple:
1 make 2 then copy the libstockadjust.so to java.library.path. As a test, you can run the jar like this : java -cp stock-adjust-1.0-SNAPSHOT.jar com.creditease.toumi.AdjustApi