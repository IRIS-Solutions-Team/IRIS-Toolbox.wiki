```
├── DataManagement
│   ├── +databank
│   │   ├── +fromECB
│   │   ├── +fromFred
│   │   └── +fromIMF
│   ├── @ExcelSheet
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
│   ├── @model  --> ../StructuralModeling/@Model
├── Plugins
│   └── +rephrase
├── Reporting
│   └── +databank
│       ├── +chartpack
│       └── @Chartpack
├── StructuralModeling
│   ├── @Explanatory
│   ├── @Model <-- ../Legacy/@model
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