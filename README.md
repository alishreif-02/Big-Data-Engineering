# Big Data Engineering Labs

Eight hands-on labs and one bonus notebook explore how to store, move and analyse data with Hadoop and Apache Spark. The first exercise uses seven customers and four orders. The final lab compares two ways to answer the same eight questions about nearly five million network connections.

**New to data engineering?** Start with [Lab 1](01_Intro_practice.ipynb) for a small example you can check by hand. For a Spark introduction, try [Lab 5](05_Spark_DataFrames.ipynb). For network traffic analysis, work through [Lab 6](06_Spark_formats_and_RDDs.ipynb) before [Lab 8](08_Structured_data.ipynb).

## Notebook guide

| Lab | Notebook | What you'll do |
| --- | --- | --- |
| 1 | [Customer orders](01_Intro_practice.ipynb) | Read tab-separated files in Python, group orders by customer and check how repeat orders affect the totals. |
| 2 | [Hadoop Distributed File System](02_HDFS.ipynb) | Upload a NASA access log, copy and retrieve files, inspect block locations and compare NameNode metadata with DataNode storage. |
| 3 | [MySQL to HDFS with Sqoop](03_Sqoop.ipynb) | Explore a retail database, import selected rows and columns, transfer a SQL query result and compress the output. |
| 4 | [Hive and Pig](04_Hive_and_Pig.ipynb) | Create Hive tables, join customers with orders and use Pig Latin to count words in a text file. |
| 5 | [Spark DataFrames and SQL](05_Spark_DataFrames.ipynb) | Analyse FIFA player data, rank players by potential improvement and convert market values such as `â¬450K` into numbers before comparing clubs. |
| Bonus | [Web server logs](05_extra_Web_logs.ipynb) | Parse 300,000 generated requests into nine fields with Hive and Spark. Find the busiest hour, most visited URLs and most common user agents. |
| 6 | [Spark data formats and RDDs](06_Spark_formats_and_RDDs.ipynb) | Explore a sample of KDD Cup 99 network traffic with SQL and charts. Count labelled events with `map`, `filter` and `reduceByKey`, then inspect lineage and caching. |
| 7 | [Hugging Face datasets with PySpark](07_Hugging_Face_provisional.ipynb) | Load IMDb reviews three ways using the Datasets library, a Parquet file and the `pyspark_huggingface` connector. |
| 8 | [Network traffic analysis at scale](08_Structured_data.ipynb) | Solve eight exercises using both Spark RDDs and DataFrames. Check that the answers agree for service counts, connection duration, source bytes and traffic grouped by label and protocol. |

## Run a lab in Google Colab

1. Download the repository using **Code â Download ZIP** and extract it.
2. Open [Google Colab](https://colab.research.google.com/) and select **File â Upload notebook**. Choose one `.ipynb` file.
3. Start a fresh Python CPU runtime for each lab. Run the cells in order. The Hadoop setup cells can take several minutes.
4. When prompted, upload the files listed below from the extracted `data/` folder. Colab stores runtime files under `/content`. If the runtime resets, rerun setup and upload the files again.

| Lab | Input files and downloads |
| --- | --- |
| 1 | Upload `Customers.txt` and `Orders.txt`. |
| 2 | Obtain `access_log_NASA` separately using the link in section 2 of the notebook. Access may be restricted. |
| 3 | Setup downloads the retail database. If the download fails, upload `retail_db.sql` to `/content` and rerun the database setup cell. |
| 4 | Upload `Customers.txt`, `Orders.txt`, `Sample.txt` and `wordcount_simple.txt`. |
| 5 | Upload `CompleteDataset.csv`. |
| Bonus | The notebook generates the web logs with a fixed seed. |
| 6 | Setup downloads `kddcup.data_10_percent.gz`. You can also upload the compressed sample manually. |
| 7 | Keep internet access enabled for the public IMDb dataset. |
| 8 | Upload the full `kddcup.data.gz` file. Leave it compressed. |

## Check your results

- **Customer joins** â Four customers have no orders and one customer has two. A left join on customer ID should therefore return eight rows for seven customers.
- **Network traffic** â Lab 6 uses a sample with **494,021 records**. Lab 8 uses the full dataset with **4,898,431 records**. If Lab 8 reports the smaller count, check which file you uploaded.
- **RDD and DataFrame comparison** â Lab 8 checks each pair of answers on the same input. For grouped counts, compare the values for each key because Spark can return rows in different orders.
