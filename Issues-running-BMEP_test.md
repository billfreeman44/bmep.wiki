If you're having issues with BMEP_test, here may be some solutions based on which step the test failed.

# 0

    IDL> bmep_test
    % Attempt to call undefined procedure/function: 'BMEP_TEST'.
    % Execution halted at: $MAIN$  

You need to run `.com bmep` before running `BMEP_test`

# 1
    % BMEP_TEST: idl ver must be 8.1 or greater
    % Execution halted at: BMEP_TEST        5577 /Users/bill/IDLprograms/bmep/bmep.pro

you need idl v8.1 or higher to run BMEP.  Time to upgrade!

# 2

# 3

    No protocol specified
    % PLOT: Unable to connect to X Windows display: :0.0
    % PLOT: Unable to open X Windows display.
            Is your DISPLAY environment variable set correctly?
    % Execution halted at: BMEP_TEST        5776 /Users/mosdef/Software/idl/bmep/bmep.pro
    %                      $MAIN$          

If you're connecting to a computer remotely, you need X11 forwarding.  Use the `-x` option, I believe.

# 4

# 5