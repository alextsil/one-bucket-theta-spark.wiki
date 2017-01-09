taken from : http://stackoverflow.com/questions/30074272/spark-how-to-run-a-standalone-cluster-locally


./bin/spark-submit --executor-memory 1G --class "Main" --master spark://shqa:7077 /home/alextsil/Downloads/firsttry.jar **2** /media/alextsil/sparkPerfData/tpcds/store/part-r-00000-6f481877-b677-415c-b8c7-1ac8d85573f1.snappy.parquet /media/alextsil/sparkPerfData/tpcds/customer_address/part-r-00000-058f9f85-1fb3-462f-9665-1c1919ab1556.snappy.parquet


./bin/spark-class org.apache.spark.deploy.worker.Worker spark://shqa:7077 -c 1 -m 1G
