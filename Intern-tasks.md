See Clickhouse database at http://dash.tabix.io/

Example:

```
SELECT * 
FROM gene_families 
WHERE feature='UniRef90_A0A174Y6G0';
```
Read-only user "reader" with password "reader" that you can share with folks if you like (or is it "default" and "default_password"?). The gene family table is loaded--11 Billion rows, 136GB compressed.

Tasks:

	1. Document an example like this using the website, also including filtering by samples, showing the data available and returned
	2. Repeat 1 using R and Python clients
	3. Repeat 1-2 using the bigquery database (https://console.cloud.google.com/bigquery?project=omicidx-338300&ws=!1m5!1m4!4m3!1somicidx-338300!2sbiodatalake!3scmgd)
        4. Make sure data are the same as from curatedMetagenomicData Bioconductor package (not on all samples, just a small subset!)