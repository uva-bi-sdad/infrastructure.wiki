## Use so that LIKE and ILIKE will work with an index
### This will be fast: select count(*) from corelogic_usda.usda_deed_2005 where fips like '51%';

`CREATE INDEX corelogic_usda_2006_fips_trgm_idx ON corelogic_usda.usda_deed_2006 USING GIST (fips gist_trgm_ops);`