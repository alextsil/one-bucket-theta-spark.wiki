taken from : http://stackoverflow.com/questions/30074272/spark-how-to-run-a-standalone-cluster-locally

./bin/spark-submit --executor-memory 768M --class "Main" --master spark://shqa:7077 /home/alextsil/Downloads/firsttry.jar 4

./bin/spark-class org.apache.spark.deploy.worker.Worker spark://shqa:7077 -c 1 -m 768M
