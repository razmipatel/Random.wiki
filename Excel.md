=TRIM(RIGHT(A1,LEN(A1)-FIND("@",SUBSTITUTE(A1,"/","@",LEN(A1)-LEN(SUBSTITUTE(A1,"/",""))))))


=VLOOKUP(B2, 'sub-mga-tst-neu-001'!B:C, 2, FALSE)

=XLOOKUP(TRIM(B2), 'sub-mga-tst-neu-001'!B:B, 'sub-mga-tst-neu-001'!C:C, "Not Found")

=VLOOKUP(TRIM(B2), 'sub-mga-tst-neu-001'!B:C, 2, FALSE)