================ =============
    Setting          Value
================ =============
Library          BuiltIn
Library          DigitalWrite
Test Setup       \          
Test Teardown    \         
================ =============

============== =============
   Variable         Value
============== =============
${PIN}         0
${HIGH}        1
${LOW}         0
============== =============

==================== ============= =============== ================
    Test Case           Action        Argument        Argument
==================== ============= =============== ================
Write high to pin    Write High    ${PIN}          ${HIGH}
Check high from pin  Check High    ${PIN}          ${HIGH}
Write low to pin     Write Low     ${PIN}          ${LOW}
Check low from pin   Check Low     ${PIN}          ${LOW} 
==================== ============= =============== ================

============= ================= ============== ==============
   Keyword    \                 \              \
============= ================= ============== ==============
Check High    [Arguments]       ${pin}         ${highValue}
\             Should Be Equal   ${pin}         ${PIN}
\             Should Be Equal   ${highValue}   ${HIGH}
Check Low     [Arguments]       ${pin}         ${lowValue}
\             Should Be Equal   ${pin}         ${PIN}
\             Should Be Equal   ${lowValue}    ${LOW}   
============= ================= ============== ==============