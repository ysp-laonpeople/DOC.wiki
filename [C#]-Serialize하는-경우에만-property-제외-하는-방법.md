* Class를 Json으로 Serialize와 Desirialize 하는 경우는 빈번하게 일어납니다.
* 하지만 특정 속성값을 제외해야 하는 경우가 필요합니다.
* 예를들어  ID라는 항목은 Set의 경우에는 제외해야하지만 Get의 경우에는 포함되어야합니다.
* 관련된 Attribute와 override 함수를 설명합니다.

```csharp
        private string _idSaved;
        [DataMember(EmitDefaultValue = false)]
        public string _id { get; set; }
```
* https://docs.microsoft.com/ko-kr/dotnet/api/system.runtime.serialization.datamemberattribute.emitdefaultvalue?view=net-5.0
* serialize 여부를 설정합니다.
  
```csharp
        void OnSerializing(StreamingContext context)
        {
            this._idSaved = this._id;
            this._id = default(string); // will not be serialized
        }
        [OnSerialized]
        void OnSerialized(StreamingContext context)
        {
            this._id = this._idSaved;
        }
```
serialize시 제외 할 항목에 대해서 재정의 합니다.

``` csharp
[DataContract]
    public class Recipe
    {
        private string _idSaved;
        [DataMember(EmitDefaultValue = false)]
        public string _id { get; set; }
        [DataMember]
        public string name { get; set; }
        [DataMember]
        public List<Light> lights { get; set; }
        [DataMember]
        public List<Camera> cameras { get; set; }
        
        public Recipe(string name)
        {
            this.name = name;
            lights = new List<Light>();
            cameras = new List<Camera>();
        }
        public Recipe()
        { 
        }
        void OnSerializing(StreamingContext context)
        {
            this._idSaved = this._id;
            this._id = default(string); // will not be serialized
        }
        [OnSerialized]
        void OnSerialized(StreamingContext context)
        {
            this._id = this._idSaved;
        }
    }
```
* RestAPI를 통해 GET 하는 경우에는 Desirialize하기 때문에 _id라는 항목이 포함되지만 POST하는 경우에는 Serialize 하기 때문에 _id는 항목에 포함되지 않습니다.
