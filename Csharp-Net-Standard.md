We provide netstandard 1.3 templates out of the box.

# Features

We support client generated using this template on all the .net runtimes supported by .netstandard 1.3. 
It means that generated client supports .Net 452, .Net462 and NetCoreApps but also Xamarin.Ios and Xamarin.Android apps.

* DTO classes generation
* Supports for CancellationToken on operations
* Supports for dependency injection
* Uses an HttpClientFactory : which means underlying default HttpMessageHandler can be replaced by your own to do various things such as providing mocks, logging or using native message handlers on Xamarin.Ios and Xamarin.Android.
* Support for Polly Policies : with this you can easily add retry policies and advanced error handling/retry policies without crippling your code.
* Type mapping : Type from swagger schema can be remapped to type provided by a library (e.g. JsonPatch)

# Options
```json
 "templateOptions": {
                "clientName": "myClient",
                "projectGuid": "someGuid",
                "rootNamespace": "My.Client.Namespace",
                "operation": {
                    "onError": {
                        "useOkSchema": true
                    }
                }
            }
```