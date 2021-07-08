* 내용은 추후 보충 필요
* assigned 시점에 offset을 초기화합니다.

``` csharp
EnableAutoCommit = false
```
자동 커밋을 fasle해야 offset 변경이 적용됩니다.


``` csharp
private static TopicPartitionOffset GetPartitionOffset(AutoOffsetReset offsetReset, TopicPartition partition)
{
	return new TopicPartitionOffset(
		partition.Topic,
		partition.Partition,
		AutoOffsetReset.Latest == offsetReset ? Offset.End : Offset.Stored);
}

this.consumer = new ConsumerBuilder<Ignore, string>(new ConsumerConfig()
{
	GroupId = this.kafkaConfig.GroupID,
	BootstrapServers = $"{ kafkaConfig.Host }:{kafkaConfig.Port}",
	AutoOffsetReset = AutoOffsetReset.Earliest,                    
	EnableAutoCommit = false,   
	//Debug = "topic,metadata"

})
.SetPartitionsRevokedHandler((c, partitions) =>
{
	Console.WriteLine($"Revoking assignment: [{string.Join(", ", partitions)}]");                

})
.SetPartitionsAssignedHandler((c,partitions) => {
	Console.WriteLine($"Assignment: [{string.Join(", ", partitions)}]");
	if(this.AssignedPartitionsMessage != null)
		this.AssignedPartitionsMessage(this, null);
	List<TopicPartitionOffset> offsetPartitions =
		partitions.Select(partition => GetPartitionOffset(this.isOffsetReset? AutoOffsetReset.Latest : AutoOffsetReset.Earliest, partition))
		.ToList();
	return offsetPartitions;
})
.Build();    

```