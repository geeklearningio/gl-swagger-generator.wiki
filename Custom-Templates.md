# Getting Started

## Load custom templates

### With Gulp

Just add an array with custom template directories as a second argument.
```
gulp.task('swagger:ts', function () {
    return gulp.src('./api-swagger.json')
        .pipe(swaggerGenerator({
            "language": "typescript",
            "framework": "angular",
            "version": "1.5",
            "mode": "singleFile",
            "dependencies": {

            },
            "mediaTypesPriorities": {
                "application/json": 1
            },
            "ambientTypes": [
            ],
            "templateOptions": {
                "clientName": "MyClient",
                "module": "MyModule"
            }
        }, ["mycustomtemplatespath"]))
        .pipe(gulp.dest("./ClientDirectory"));
});
```

## The manifest file

The manifest file provides informations about your template to the generator.
It first should provide the template name in the form of language-framework_or_custom_name-version. It should match the directory structure. When looking up for templates, the generator will look in `mycustomtemplatespath/language/framework_or_custom_name/version` directory.

## Generation Context Layout

```
-- root
   |
   -- host
   -- basePath
   -- definitions : list of swagger definitions
      |
      -- name: string, formatted definition name (usually by definition filters)
      -- rawName: string, unformatted definition name
      -- properties: IProperty[];
      -- ancestorRef: string;
      -- ancestor: IDefinition;

      -- isInitialized: boolean; internal
      -- shouldIgnore: boolean; indicates that this definition has been marked to be ignored (mostly when replaced by an imported type)

    

   -- operations : when a selector is used, it contains the selected part of the full generation context
      |
      -- args : IArgument
         |
         -- name: string, formatted definition name (usually by definition filters)
         -- rawName: string, unformatted definition name
         -- in: string, `query`or `body`or `formData` or `header` see Swagger documentation for more information
         -- description: string;
         -- optional: boolean;
         -- abstractedType: IAbstractedType, see [generator type abstraction](type-abstraction) for more information
         -- type: IType, see [custom-language-pack](custom-language-pack) for more information
         -- sourceParameter: swagger.IParameterOrReference, untransformed swagger object.
      -- 

   -- dependencies : template and additional user dependencies.
   -- ambientTypes : Imported types from user dependencies.
   -- allNamespaces : [Subject to change] namespaces.
```


## Template Context Layout

```
-- root
   |
   -- api : always contains the full generation context
   -- data : when a selector is used, it contains the selected part of the full generation context
   -- options : it contains the templateOptions passed to the generator by the user.
```

