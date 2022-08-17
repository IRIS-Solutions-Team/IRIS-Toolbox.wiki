```
├── DataManagement
│   ├── +databank
│   │   ├── +fromECB
│   │   ├── +fromFred
│   │   └── +fromIMF
│   ├── @ExcelSheet
│   ├── @NamedMatrix    <-- @namedmat
│   ├── @Series   <-- @tseries, @TimeSubscriptable
│   ├── @TimeSubscriptable --> @Series
│   ├── @namedmat
│   └── @tseries --> @Series
├── Daters
│   ├── @Dater
├── Estimation
│   ├── @SystemPrior
│   ├── @SystemPriorWrapper
│   ├── @SystemProperty
├── Legacy
│   ├── @grouping
│   ├── @model  --> @Model
├── Plugins
│   └── +rephrase
├── Reporting
│   └── +databank
│       ├── +chartpack
│       └── @Chartpack
├── StructuralModeling
│   ├── @Explanatory
│   ├── @Model
│   ├── @Plan
│   └── Slang
├── TimeSeriesModeling
│   ├── +dummy
│   ├── @Armani
│   ├── @Dynafit
│   ├── @ParamArmani
│   ├── @SVAR
│   ├── @VAR
├── Utilities
│   ├── +textual
    ├── +visual

```