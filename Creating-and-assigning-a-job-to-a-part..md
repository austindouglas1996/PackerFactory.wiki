How to assign a part object a job object. Each job is assigned to a part to make sure orders are not confused and mislabled. The process is simple.

```C#
Part NewPart = new Part();
NewPart.Name = "FirstPart";
NewPart.Description = "Our first part!";

Job NewJob = new Job();
NewJob.Part = NewPart;
NewJob.Name = "123456";
```
