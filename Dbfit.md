
down dbfit
copy all *.jar lib to dblib



!contents -R2 -g -p -f -h

!path FitNesseRoot\dbfitlib\*.jar

!define COLLAPSE_SETUP {true}
!define COLLAPSE_TEARDOWN {true}

|dbfit.MySqlTest|

!|Connect|172.16.84.77:8082|sa||jdbc:h2:tcp://localhost/~/test|

!|Query|select 'col2' as x from test_table1|
|x                                         |
|col2                                      |



http://dbfit.github.io/dbfit/docs/getting-started.html
http://dbfit.github.io/dbfit/docs/reference.html#query