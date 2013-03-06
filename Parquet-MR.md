Parquet-mr is the java implementation of the Parquet format to be used in Hadoop.
Integration with Pig and Map/Reduce are provided

## Apache Pig integration
A Loader and a Storer are provided to read and write Parquet files with Apache Pig

## Map/Reduce integration

### Thrift
Thrift mapping to the parquet schema is provided using a TBase extending class.
You can read and write parquet files using Thrift generated classes;

### Create your own objects
* The ParquetOutputFormat can be provided a WriteSupport to write your own objects to an event based RecordConsumer.
* the ParquetInputFormat can be provided a ReadSupport to materialize your own POJOs by implementing a RecordConverter


## [Column striping and record assembly explained](https://github.com/Parquet/parquet-mr/wiki/The-striping-and-assembly-algorithms-from-the-Dremel-paper)
