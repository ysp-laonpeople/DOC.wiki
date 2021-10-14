topic의 partition에 message가 쌓이는 경우 반드시 처리 할 필요가 없는 경우가 있습니다.
실시간으로 수신되는 Message만 처리해야 하는 경우 Offset을 Reset해서 쌓여있는 Message들을 무시하도록 합니다.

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
this.isOffsetReset이 True인 경우에는 offset을 최근위치로 초기화 합니다.
this.isOffsetReset이 False인 경우에는 완료되지 않는 위치부터 처리되게 됩니다.