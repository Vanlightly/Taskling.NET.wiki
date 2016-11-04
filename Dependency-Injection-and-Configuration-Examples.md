## Configuration
Implement the interface IConfigurationReader. In the example below the implementation reads from the application's app.config.

```c#
public class ConfigReader : IConfigurationReader
{
    public string GetTaskConfigurationString(string applicationName, string taskName)
    {
        var key = applicationName + "::" + taskName;
        return ConfigurationManager.AppSettings.Get(key);
    }
}
```

## Dependency Injection
An example of registering the TasklingClient and IConfigurationReader implementation with Autofac.
```c#
builder.Register<TasklingClient>(x => new TasklingClient(new ConfigReader())).As<ITasklingClient>();
```

## Instantiating the ITasklingClient Without Dependency Injection
```c#
ITasklingClient tasklingClient = new TasklingClient(new ConfigReader());
```