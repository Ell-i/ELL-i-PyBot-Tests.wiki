================ ==============================
    Setting          Value
================ ==============================
Library          BuiltIn
Library          ../../test-scripts/TimeMillis
Test Setup       \          
Test Teardown    \         
================ ==============================


============== =============
   Variable         Value
============== =============
${PIN}         0
${HIGH}        1
${LOW}         0
${TIME}        0
${TENSECONDS}  ${false}
============== =============

=========================== =============== =============== ================
    Test Case               Action          Argument        Argument
=========================== =============== =============== ================
Set the pin to high         Write High      ${PIN}          ${HIGH}
Note time till ten seconds  ${TIME}=        Note Time       \
Check the time              ${TENSECONDS}=  Check Time      ${TIME}
\                           Should Be Equal ${TENSECONDS}   ${true}
Set the pin to low          Write Low       ${PIN}          ${LOW} 
=========================== =============== =============== ================

============= ================= ============== ==============
   Keyword    \                 \              \
============= ================= ============== ==============
Write High    [Arguments]       ${pin}         ${highValue}
\             Should Be Equal   ${pin}         ${PIN}
\             Should Be Equal   ${highValue}   ${HIGH}
Write Low     [Arguments]       ${pin}         ${lowValue}
\             Should Be Equal   ${pin}         ${PIN}
\             Should Be Equal   ${lowValue}    ${LOW}   
Check Time    [Arguments]       ${time}        \
\             Should Be Equal   ${time}        ${TIME}
============= ================= ============== ==============