Original query taken from : https://github.com/databricks/spark-sql-perf/blob/master/src/main/scala/com/databricks/spark/sql/perf/tpcds/ImpalaKitQueries.scala#L49

Edited query : `select count(*) from customer_address join store on store.s_zip <> customer_address .ca_zip`