# Concept
Add the ability to do unit testing with the BOINC source code after compiling the source tree.  

# Design
Add folder called gtest.  Inside of that folder will have multiple folders that match what we have on the main directory of BOINC.  What this means is that if you have ${BOINC_DIR}/sched then we will have ${BOINC_DIR}/gtest/sched created as well.  Each folder will create it's own Makefile from configure so that if you only build the server components then only those tests will be activated in your build environment.  Once 'make' is run, then you would only need to call 'make test' to have the unit tests run within your build environment.

# Code naming
Each set of tests that are focused with a specific set of functions defined in a file need to be named test_<file>.cpp.  This means that if you are working with functions inside of ${BOINC_DIR}/lib/str_util.cpp, you would need to create a new file in ${BOINC_DIR}/gtest/lib/test_str_util.cpp.  Adding test_ to the front will help prevent googletest from being confused by multiple files named similar. 

Inside each file you will need to name the namespace for the tests as well as the class.  These should have the same name as the file used to help decrease collisions.  If the file created was test_str_util.cpp, then the namespace and class need to be named test_str_util. 

TEST_F functions created should focus on an individual function at a time.  Also, the name of the function should be part of what is passed to the TEST_F call.  This means that if you're testing nbytes_to_string() function, then you need to pass it like this to TEST_F.   TEST_F(test_str_util, nbytes_to_string).  This will allow us to put all the test associated with that function into the same area.  This will make reading the results from the tests run easier.  

Also, for this to work properly, it is assumed that at the same level as your ${BOINC_DIR} directory, that you have googletest setup.  


#Setup googletest
    git clone https://github.com/google/googletest.git
    cd googletest
    git pull
    cd googletest/make
    make

# Notes
Currently for an example, I did not write the Makefiles to run properly with configure but they are designed to run against someone with these options passed via configure.  ( ./configure --disable-client --disable-manager ).  After running make in your main BOINC directory, change your directory to gtest and run 'make -f Makefile.gtest', then 'make -f Makefile.gtest test'.

# Pull request/visable code
I have opened a pull request to help visualize the changes listed in this document.  https://github.com/Uplinger/boinc/pull/1   

You should be able to clone (https://github.com/Uplinger/boinc.git) and then checkout branch 'gtest'.