```
"customSchemaVisitors" : [
                `() => { 
                    return {
                        "visitRoot" : (api) => api.basePath = undefined,
                        "visitOperation" : (verb, operation) => {
         
                            if (operation.operationId === 'devices_getUpdateDevicesStatus') {
                                    if (operation.parameters[0].name === 'release_id') {
                                        operation.operationId = operation.operationId + '_byRelease';
                                        console.warn('renaming devices_getUpdateDevicesStatus', operation);
                                    }
                                }
                        },
                        "visitOperationParameter" : (parameter, index) => {
                            if (parameter.name === 'params') {
                                parameter.name = 'someParams';
                                console.warn('renaming params to someParams', parameter)
                            }
                        }
                    }
                }`
            ],
```