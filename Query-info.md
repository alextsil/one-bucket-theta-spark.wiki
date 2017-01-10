Original query taken from : https://github.com/databricks/spark-sql-perf/blob/master/src/main/scala/com/databricks/spark/sql/perf/tpcds/ImpalaKitQueries.scala#L49

Implemented query : `select store.s_store_sk from store 
join customer_address on (store.s_zip = customer_address.ca_zip)
where substr(ca_zip, 1, 5) <> substr(s_zip, 1, 5)`