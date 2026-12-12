# Big Data Engineering Labs

This collection includes eight labs numbered 2–9, a bonus web log exercise and a group project on software vulnerability data. The notebooks cover distributed storage, data ingestion and analysis with Hadoop and Apache Spark.

Start with Lab 2 for Hadoop or Lab 5 for Spark. Labs 8 and 9 compare two PySpark approaches on structured network records and unstructured log messages.

## Notebook guide

| Lab | Notebook | What you'll do |
| --- | --- | --- |
| 2 | [02_HDFS.ipynb](02_HDFS.ipynb) | Upload a NASA access log, copy and retrieve files, inspect block locations and compare NameNode metadata with DataNode storage. |
| 3 | [03_Sqoop.ipynb](03_Sqoop.ipynb) | Explore a retail database, import selected rows and columns, transfer a SQL query result and compress the output. |
| 4 | [04_Hive_and_Pig.ipynb](04_Hive_and_Pig.ipynb) | Create Hive tables, join customers with orders and use Pig Latin to count words in a text file. |
| 5 | [05_Spark_DataFrames.ipynb](05_Spark_DataFrames.ipynb) | Analyse FIFA player data, rank players by potential improvement and convert market values such as `€450K` into numbers before comparing clubs. |
| Bonus | [05_extra_Web_logs.ipynb](05_extra_Web_logs.ipynb) | Parse 300,000 generated requests into nine fields with Hive and Spark. Find the busiest hour, most visited URLs and most common user agents. |
| 6 | [06_Spark_formats_and_RDDs 2.ipynb](06_Spark_formats_and_RDDs%202.ipynb) | Explore a sample of KDD Cup 99 network traffic with SQL and charts. Count labelled events with `map`, `filter` and `reduceByKey`, then inspect lineage and caching. |
| 7 | [07_Hugging_Face.ipynb](07_Hugging_Face.ipynb) | Load IMDb reviews three ways using the Datasets library, a Parquet file and the `pyspark_huggingface` connector. |
| 8 | [08_Structured_data.ipynb](08_Structured_data.ipynb) | Solve eight exercises using both Spark RDDs and DataFrames. Check that the answers agree for service counts, connection duration, source bytes and traffic grouped by label and protocol. |
| 9 | [09_UnStructured_Data_PySpark.ipynb](09_UnStructured_Data_PySpark.ipynb) | Compare RDD and DataFrame execution times across seven log analysis tasks, including timestamp extraction, log level counts and commit parsing with regular expressions. |
| Project | [Group_81_CN7031.ipynb](Group_81_CN7031.ipynb) | Analyse BigVul data with PySpark. Select a reproducible 30% subset, run five data quality checks, clean the records and verify the row count after reloading Parquet. |

## Run a lab in Google Colab

1. Download the repository using **Code → Download ZIP** and extract it.
2. Open [Google Colab](https://colab.research.google.com/) and select **File → Upload notebook**. Choose one `.ipynb` file.
3. Start a fresh Python CPU runtime for each lab. Run the cells in order. The Hadoop setup cells can take several minutes.
4. When prompted, upload the files listed below. Colab stores runtime files under `/content`. If the runtime resets, rerun setup and upload the files again.

| Lab | Input files and downloads |
| --- | --- |
| 2 | Obtain `access_log_NASA` separately using the link in section 2 of the notebook. Access may be restricted. |
| 3 | Setup downloads the retail database. If the download fails, upload `retail_db.sql` to `/content` and rerun the database setup cell. |
| 4 | Upload `Customers.txt`, `Orders.txt`, `Sample.txt` and `wordcount_simple.txt`. |
| 5 | Upload `CompleteDataset.csv`. |
| Bonus | The notebook generates the web logs with a fixed seed. |
| 6 | Setup downloads `kddcup.data_10_percent.gz`. You can also upload the compressed sample manually. |
| 7 | Keep internet access enabled for the public IMDb dataset. |
| 8 | Upload the full `kddcup.data.gz` file. Leave it compressed. |
| 9 | Upload a log file or use the built-in demonstration data. Adjust the patterns if your log format differs. |
| Project | Setup downloads `validation_set.csv` (1.12 GB) from `ods01/BigVul` on Hugging Face. |

## Check your results

- **Customer joins** — Four customers have no orders and one customer has two. A left join on customer ID should therefore return eight rows for seven customers.
- **Network traffic** — Lab 6 uses a sample with **494,021 records**. Lab 8 uses the full dataset with **4,898,431 records**. If Lab 8 reports the smaller count, check which file you uploaded.
- **RDD and DataFrame comparison** — Lab 8 checks each pair of answers on the same input. For grouped counts, compare the values for each key because Spark can return rows in different orders.
