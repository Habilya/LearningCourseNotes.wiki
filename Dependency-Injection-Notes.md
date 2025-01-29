## Use Extension methods in IOC container for fluidity

```csharp
var builder = WebApplication.CreateBuilder(args);

// ConfigureServices starts
builder.Services.AddEndpointsApiExplorer();

// ConfigureServices ends
var app = builder.Build();


// this groups the logical services together to not pollute the configure services section
public static class SomethingServiceCollectionExtensions
{
	public static IServiceCollection AddEndpointsApiExplorer(
		this IServiceCollection services)
	{
		services.TryAddSingleton<IActionDescriptorCollectionProvider, DefaultActionDescriptorCollectionProvider>();
		services.TryAddSingleton<IApiDescriptionGroupCollectionProvider, ApiDescriptionGroupCollectionProvider>();
		services.TryAddEnumerable(
			ServiceDescriptor.Transient<IApiDescriptionProvider, EndpointMetadataApiDescriptionProvider>());
		return services;
	}
}
```

## LifeTimes of dependencies

* Singleton - Single instance of a dependency will be created and always returned throughout the lifetime of whole application
* Transient - Every time you require it, new instance of dependency will be returned
* Scoped    - Dependency lifetime is the scope of instance of a class

## GetService GetRequiredService

```csharp
// or IServiceProvider serviceProvider
var serviceProvider = services.BuildServiceProvider();

// throws an exception if unresolved service
var someservice = serviceProvider.GetRequiredService<OldFilesRemover>();
// returns null if unresolved
var someservice2 = serviceProvider.GetService<OldFilesRemover>();
```

## Resolving dependencies in service registration

```csharp
buildrt.Services.AddScoped(provider => 
{
    var logger = provider.GetRequiredService<ILogger<DurationLoggerFilter>>();
    return new DurationLoggerFilter(logger);
});
```




