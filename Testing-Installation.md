### Making and Running Test
Once the installation is complete to test TiledArray navigate to the build directory and run 

    $ make -j ta_test
    ... lines ...
    $ make test 

This will run the ta_test and tell you if it passed or failed.  

### Test Output
To see specifics of the test navigate to the following directory. 

    $ cd TA_BUILD_DIR/Testing/Temporary/
    $ less LastTest.log

This will show the output of the last test that was run.  