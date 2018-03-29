# Concept
Add the ability to do unit testing with the BOINC source code after compiling the source tree.  
# Design
Add folder called gtest.  Inside of that folder will have multiple folders that match what we have on the main directory of BOINC.  What this means is that if you have ${BOINC_DIR}/sched then we will have ${BOINC_DIR}/gtest/sched created as well.  Each folder will have it's own Makefile so that if you only build the server components then only those tests will be activated in your build environment.  