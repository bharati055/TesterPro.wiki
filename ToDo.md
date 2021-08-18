
**API File design**
1. Json file
2. Support all CRUD api operations
3. It should support header
4. URL encoded parameters
5. To support parameterised locator values

**UI File design**
1. Json file
2. Support all locators
3. It should support frames
4. To support parameterised locator values

**ENVParam File design**
1. Env specific values to be passed from here.
2. Runner file to merge TestRunner and envParam configurations.
3. should run from commandline

**AutoGen Utility**
Segregate project:
1. BaseUtils
2. CommonUtils
3. UIUtils
4. APIUtils
5. DriverUtils
6. ChromeDriveUtils
7. FireFoxDriveUtils
8. EdgeDriveUtils

**AutoGen Utility**
1. Using .ui file generate >> Page and tester classes.
2. Using .api file generate >> Page and tester classes.
3. Using .feature file generate >> step definition classes.


