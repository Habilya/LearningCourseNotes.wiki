## use Extension methods in IOC container for fluidity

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