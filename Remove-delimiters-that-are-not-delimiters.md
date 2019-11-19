## Remove pipes that are in text and not being used as delimiter
e.g. "FIPS CODE"|"UNFORMATTED **|** APN"|"APN SEQUENCE NBR"

`sed -E 's/\|([A-Za-z0-9 ])/\1/g' file > newfile`

## Remove double quotes that are inside text and not delimiting text
e.g. "FIPS CODE"|"UNFORMATTED APN"|"APN **"** SEQUENCE NBR"

`sed -E s/'([a-zA-Z0-9 ])\"([a-zA-Z0-9 ])'/\1\2/g file > newfile`