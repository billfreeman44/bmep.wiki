2014/05/09 - Added an actual width column to extract_info program and output.  it adds !!! to the end if the widths are different than the others extracted.  Added support to use cont mode and regular mode when getting the profile, though this is largely irrelevant, since the profile and error are saved.

2014/05/08 - fixed crash in the X command. Added display redshift to Z command. changed wait time in X to 0.3 instead of 3 secondsmoved bmep_mosdef_getinfo to its own file.  I think it should work with normal mosfire data too though.  Maybe add mosdef keyword. Also created a bmep_redshift_analyze.pro.  This cuts out duplicates in the 00_redshift file. It also prints out each possible redshift with the number of different lines used to get that redshift. will add more to this later.  


